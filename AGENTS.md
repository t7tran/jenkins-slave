# AGENTS.md

This file provides guidance to AI agents when working with code in this repository.

## What this is

A single Docker image: a fat Jenkins inbound (JNLP) agent built on `ubuntu:26.04`, carrying the toolchains our pipelines need (multiple JDKs, Maven, Node via nvm, Salesforce CLI and plugins, PHP/Composer, Docker, gcloud, AWS/Azure CLIs, kubectl, Helm, Terraform, Trivy, Semgrep, SOPS, Chrome for Puppeteer, and so on). There's no application code and no test suite; the "build" is the image.

## Commands

```bash
docker build -t docker-jenkins-slave:dev .
```

The build is slow (many downloads) and amd64-only — several installers hard-code `amd64`/`x86_64` URLs. Smoke-test a tool without starting the agent by overriding the entrypoint:

```bash
docker run --rm --entrypoint bash docker-jenkins-slave:dev -lc 'java -version; mvn -v; . /nvm/nvm.sh && nvm ls; sf --version'
```

CI (`.github/workflows/build.yml`) builds on push/PR to `master` and monthly, then runs a Trivy scan (CRITICAL/HIGH) uploaded to GitHub code scanning. Pushing a `v*` tag (`release.yml`) creates a GitHub release and pushes `ghcr.io/<owner>/<repo>:<semver>` (no `latest`).

## How the image is put together

- **`Dockerfile`** — multi-stage. `jenkins/inbound-agent` (`jnlp` stage) only supplies `agent.jar` and the `jenkins-agent` launcher; `alpine/helm` only supplies the `helm` binary. The final stage replicates the upstream inbound-agent user setup (`jenkins` uid/gid 1000, `AGENT_WORKDIR`, volumes), then runs `rootfs/setup.sh` and deletes it.
- **Every pinned tool version lives in the `ENV` block at the top of the `Dockerfile`**, each with a comment linking to where to find new releases. `setup.sh` reads them with `${VAR:?}` so a missing version fails the build. Tools without a pin (apt packages, kubectl, Chrome, Semgrep, composer, azure-cli) float to whatever's current at build time.
- **`rootfs/`** is copied to `/` (owned 1000:1000). `.dockerignore` excludes everything else from the context.
- **`rootfs/setup.sh`** — the single install script, one banner-delimited section per tool, runs with `bash -ex`. Ends with apt/tmp cleanup.
- **`rootfs/entrypoint.sh`** — runs as root at container start: moves the dotfiles from `/home/source` into `/home/jenkins` (the home dir is a volume, so they can't be baked in directly), sets the timezone from `$TZ`, optionally activates a gcloud service account (`$SERVICE_ACCOUNT_JSON`), selects the JDK via `update-alternatives` from `$JDKVERSION` (8/11/25), optionally sources `$INIT_SCRIPT`, then drops to `jenkins` with `gosu` and launches `jenkins-agent`. The agent itself must always run on JDK 25, so a lower `$JDKVERSION` only changes the build JDK.
- **`rootfs/usr/local/bin/ssf`** — wrapper copied over every nvm Node version's `sf`/`sfdx` binary to strip lines containing "password" from output. `SSF_BYPASS=yep` skips the filter; a few subcommands are allow-listed in the `case`.
- **`rootfs/usr/local/bin/nvm-sh`** — lets `setup.sh` call `nvm` (a shell function) as a command. The `sf` CLI is installed into each Node version through `$NVM_DIR/default-packages`; `sf` plugins are installed as `jenkins` then moved to `/usr/local/share/sf` (root-owned) and symlinked back.

When adding or removing a Node version, JDK or Maven version, check both `setup.sh` and `entrypoint.sh` (JDK paths, `JAVA_HOME` check) stay in step.

## Routine maintenance and releases

Most commits are one of two kinds, touching only the `Dockerfile`:

1. **"Upgrade various tools to the latest versions"** — bump the `ENV` version pins.
2. **"Update inbound-agent image to tag `<tag>`"** — bump the `jenkins/inbound-agent:<tag>-jdk25` base, the matching `ARG VERSION=<remoting version>` (the tag minus the trailing `-N`), the Docker Hub link comment above `FROM`, and usually the `alpine/helm` tag too.

Release tags follow `v<remoting build>.<inbound-agent image revision>.<patch>`. For example, inbound-agent `3396.ve02b_5cde31b_2-3` is released as `v3396.3.0`; a later fix on the same base becomes `v3396.3.1`.
