# Research: sources/ccache/misc/build-ccache-with-itself

## Purpose
This script bootstraps ccache, installs it, rebuilds ccache using itself as the compiler launcher, and prints cache-hit statistics for that rebuild.

## Important APIs/Data Structures
- Environment inputs: `BUILDDIR`, `CCACHE_LOC`, `CMAKE_PARAMS`, `EXTRA_CMAKE_BUILD_FLAGS`, `JOBS`, `VERBOSE`.
- Internal function: `build_ccache()`.
- Runtime environment variables: `CCACHE_DIR`, `CCACHE_STATSLOG`, and launcher-related additions to `CMAKE_PARAMS`.

## Control Flow
It performs an initial bootstrap build and install, deletes the build tree, configures launcher-based self-hosting, clears any `/usr/local/bin/gcc` and `g++` symlinks, builds once against an empty cache, prints stats, rebuilds against a warm cache, then summarizes misses from `CCACHE_STATSLOG` and general log stats.

## Dependencies
It depends on a successful install into `/usr/local`, a working `ccache` binary on `PATH`, and a build environment where compiler launchers are honored by CMake.

## Integration Points
- Often run through `misc/build-in-docker`.
- Exercises end-to-end integration between build-system launcher support and ccache runtime statistics collection.

## Risks
The script mutates `/usr/local/bin/gcc` and `/usr/local/bin/g++`, which is invasive and best suited to disposable containers. It also assumes `/usr/local/bin/ccache` is the correct installed launcher path.

## Test/Build Signals
The main signals are a successful second build, `ccache -sv` output showing hits, and `ccache --show-log-stats -v` summarizing rebuild behavior.
