# Research: sources/ccache/misc/build-in-docker

## Purpose
This script runs the standard CI build workflow inside a named Docker image, with mounted source and cache volumes for repeatable local cross-distro testing.

## Important APIs/Data Structures
- Positional input: Dockerfile subdirectory `NAME`.
- Environment inputs: `LAUNCHER`, `COMMAND`, `INTERACTIVE`, `NOCACHE`, `ASAN_OPTIONS`, `EXTRA_CMAKE_BUILD_FLAGS`, `CC`, `CXX`, `CFLAGS`, `CXXFLAGS`, `LDFLAGS`, `NO_TEST`, `SCAN_BUILD`, `SPECIAL`, `VERBOSE`, `CMAKE_PARAMS`.
- Volume layout: `/source`, `/ccache`, tmpfs `/builddir`.

## Control Flow
The script validates arguments, computes the repository root and Docker tag, builds the image if necessary, creates host directories for persistent ccache state, and then runs a container that executes the requested command, defaulting to `/source/ci/build`.

## Dependencies
It depends on Docker, matching `dockerfiles/<name>` content, and the repository’s CI scripts being runnable inside the container.

## Integration Points
- Wraps `ci/build` by default.
- Called by `misc/test-some-systems` and the self-hosting script example.

## Risks
The final `sh -c "$launcher $command"` composition is flexible but shell-sensitive, so quoting problems in environment-supplied launchers or commands can be hard to debug. The script assumes trusted local inputs.

## Test/Build Signals
Successful container build and a passing inner `ci/build` run are the intended signals. Persistent cache reuse across runs is an extra operational check.
