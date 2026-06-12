# Research: sources/ccache/misc/test-some-systems

## Purpose
This script drives a matrix of Dockerized build/test runs across several Linux distributions and compiler combinations.

## Important APIs/Data Structures
- Optional positional filter: `name_filter`.
- Internal helper: `build(name, cc, cxx, test_cc, cmake_params, launcher)`.
- Hard-coded distro/compiler matrix spanning AlmaLinux, Alpine, Debian, Fedora, and Ubuntu.

## Control Flow
The script computes repository-relative paths, optionally filters to one distro name, prints a banner for each planned run, conditionally injects ccache compiler-launcher flags when `ccache` is installed locally, and then invokes `misc/build-in-docker` with per-row environment variables and optional Software Collections launcher commands.

## Dependencies
It depends on Docker, the `dockerfiles/` matrix, and `misc/build-in-docker`. Some rows also depend on `scl` inside the container image.

## Integration Points
- Reuses the standard `ci/build` flow inside containers.
- Provides a manual smoke matrix around the project’s CMake and compiler-argument handling.

## Risks
The matrix is manually curated and can go stale as distros evolve. Some rows intentionally disable testing due to known doctest issues, so success does not imply full functional coverage on those targets.

## Test/Build Signals
Each inner Docker build run is its own signal. The script’s printed matrix banners make it easy to correlate failures with distro/compiler combinations.
