# Research: sources/distcc/docker/build.sh

## Purpose
`docker/build.sh` builds distcc Docker images for several compiler toolchains, then uses those images to run the standard distcc bootstrap/build/test sequence inside containers.

## Important APIs/Data Structures
- Default compiler image list: `gcc-4.8`, `gcc-5`, and `clang-3.8`, overridden by a single CLI argument.
- Two loops: one builds compiler images, the second runs distcc builds/tests inside them.
- Output logs are written to `distcc-<compiler>.log`.

## Control Flow
The script exits on the first error. It builds a `distcc/base` image, determines which compiler variants to process, builds `distcc/<compiler>` images from variant-specific Dockerfiles, then for each compiler runs a container mounting the source tree and executing `./autogen.sh && ./configure && make clean && make && make install && make check`, redirecting all output into a per-compiler log.

## Dependencies
- Bash and Docker.
- Dockerfiles under `docker/base` and `docker/compilers`.
- Repository bootstrap/build scripts inside the mounted source tree.

## Integration Points
- Provides containerized validation of the same build flow used in CI.
- Useful for exercising older compiler combinations that hosted CI may not provide.

## Risks
- Uses `-it` in `docker run`, which can be awkward in non-interactive automation.
- Assumes the source tree is one directory above `docker/`.
- Compiler image versions are dated and may not remain buildable or available.

## Test/Build Signals
Build signals are successful image builds and successful containerized runs of `autogen.sh`, `configure`, `make`, `make install`, and `make check`. Detailed diagnostics are captured in the per-compiler log files.
