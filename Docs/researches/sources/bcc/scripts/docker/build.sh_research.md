# Research: sources/bcc/scripts/docker/build.sh

Source group: `group-000071-c071ea93fe0d`
Grouped report: `Docs/researches/groups/group-000071-c071ea93fe0d_research.md`

## `sources/bcc/scripts/docker/build.sh`
Docker wrapper that builds a distro-specific image and extracts package artifacts. It expects `DOCKER_REPO DOCKER_TAG OS_TAG [DISTRO]`, builds `docker/Dockerfile.${distro}` with `OS_TAG` as a build arg, then runs the image to copy `/root/bcc/*` into local `output/`. Dependencies are Docker and repo-local Dockerfiles. Integration role is package build encapsulation; risks are broad artifact copy semantics and no validation that `/root/bcc` contains only intended outputs.
