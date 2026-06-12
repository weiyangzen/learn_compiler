# Research: sources/gcc/.forgejo/workflows/build-containers.yaml

## Purpose
This Forgejo Actions workflow builds CI container images from `contrib/ci-containers` on pull requests that touch container definitions or the workflow itself. It is a maintenance pipeline for validating container recipes rather than building GCC directly.

## Important APIs/Data Structures
The top-level structures are the workflow `on` trigger and the single `containers` job. Important runtime environment settings are `STORAGE_DRIVER=vfs` and `BUILDAH_ISOLATION=chroot`, chosen to make Buildah work inside the runner's containerized environment.

## Control Flow
On eligible pull request events, the job installs dependencies, checks out the repository, then iterates over subdirectories of `./contrib/ci-containers`. For each container definition it derives a tag from either `FORGEJO_HEAD_REF` or `FORGEJO_REF_NAME`, builds the image with `build-image.sh`, lists the built image as JSON, and then removes the image and prunes leftovers.

## Dependencies
It depends on Forgejo Actions compatibility with GitHub-style workflow syntax, a `sourceware-runner`, Fedora userland tools (`dnf`, `buildah`, `git`, `nodejs`), and the `contrib/ci-containers/build-image.sh` helper script.

## Integration Points
This workflow ties repository changes under `contrib/ci-containers` to automated container validation. It integrates with the Forgejo runner environment and with container recipes maintained in-tree.

## Risks
Container workflows are sensitive to runner capabilities, especially nested container restrictions, which is why the workflow forces `vfs` and `chroot`. Tag derivation from branch names also relies on shell normalization and could collide for similar names.

## Test/Build Signals
Successful runs show each container building, being inspectable via `buildah images --json`, and being removed cleanly. Failures usually come from dependency installation, broken container recipes, or environment restrictions on image building.
