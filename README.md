# DMM amd64

Auto-rebuild of [debridmediamanager/debrid-media-manager](https://github.com/debridmediamanager/debrid-media-manager) with `linux/amd64` platform support.

## Why?

Starting from v4.0.1, upstream publishes only `arm64` images. This repo rebuilds every new release for `amd64` (Intel/AMD x86_64).

## Usage

```bash
docker pull ghcr.io/thebtf/dmm-amd64:latest
```

Or pin to a specific version:

```bash
docker pull ghcr.io/thebtf/dmm-amd64:4.0.1
```

## How it works

A GitHub Actions workflow runs daily at 06:00 UTC:

1. Checks the latest upstream tag on DockerHub
2. Compares with tags already published to GHCR
3. If new: clones upstream source, builds with `docker buildx --platform linux/amd64`, pushes to GHCR

Manual trigger is also available via `workflow_dispatch` with optional force rebuild.

## License

This repository contains only CI configuration. All application code belongs to the upstream project.
