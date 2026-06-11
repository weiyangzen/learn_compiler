# Research: sources/bpftrace/.github/include/static.sh

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/.github/include/static.sh`
- Purpose: Builds and smoke-tests a mostly static bpftrace binary inside a Docker image.
- Important symbols/configuration: `IMAGE=bpftrace-static`, `BUILD_DIR=build-static`, static CMake config, `ldd` validation against expected musl-only dependencies.
- Dependencies/integration: Used by `static.yml`; depends on `docker/Dockerfile.static`.
- Risks and study notes: The validation explicitly tolerates dynamic musl loader/libc only; script assumes GNU `diff`, `awk`, and `ldd` behavior.
