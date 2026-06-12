# Research: sources/ccache/ci/build-and-verify-package

## Purpose
This script validates the binary packaging pipeline by producing a package with Ninja, unpacking it outside the Git tree, and running the ccache test suite against the packaged binary.

## Important APIs/Data Structures
- Fixed working directory: `build_package_dir_test`.
- External tools: `cmake`, `ninja`, `mktemp`, `tar`.
- It exports `CMAKE_GENERATOR=Ninja` to force relative-path builds for better cache behavior.

## Control Flow
The script deletes any prior test directory, configures the project, builds the `package` target, creates a temporary extraction area, unpacks `ccache-*.tar.xz`, and finally runs `../test/run` with `CCACHE` pointed at the packaged binary.

## Dependencies
It depends on CPack packaging targets being configured, tar extraction support, and the repository test harness under `test/run`.

## Integration Points
- Exercises `cmake/CcachePackConfig.cmake` indirectly through the `package` target.
- Verifies that packaged layout still exposes `bin/ccache` in the archive.

## Risks
Archive name matching is glob-based and assumes a single relevant `ccache-*.tar.xz` file. The script also assumes the test harness can run correctly outside the source tree once `CCACHE` is overridden.

## Test/Build Signals
Passing `ninja -v package`, successful archive extraction, and a successful `../test/run` are the intended verification signals.
