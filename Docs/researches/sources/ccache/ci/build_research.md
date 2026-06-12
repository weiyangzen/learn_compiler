# Research: sources/ccache/ci/build

## Purpose
This is the primary CI build entrypoint. It configures a build directory, invokes CMake, builds with parallelism appropriate to the generator, prints the produced ccache version, and runs tests unless explicitly suppressed.

## Important APIs/Data Structures
- Environment inputs: `BUILDDIR`, `CCACHE_LOC`, `CMAKE_PARAMS`, `CMAKE_PREFIX`, `EXTRA_CMAKE_BUILD_FLAGS`, `JOBS`, `SPECIAL`, `TEST_CC`, `VERBOSE`, `RUN_TESTS`.
- External tools: `cmake`, `ctest`, `wine`, `getconf`.
- The `SPECIAL` dispatch is the main extension hook and turns the script into a wrapper around `ci/<name>`.

## Control Flow
The script initializes defaults, optionally enables shell tracing, and either `exec`s `ci/$SPECIAL` or performs a normal configure-build-test cycle. Build parallelism diverges for Visual Studio generators versus everything else. Test execution then branches on `RUN_TESTS` to run full `ctest`, run the Windows unit test under Wine, or skip tests.

## Dependencies
It depends on a working CMake toolchain, a build generator, and optional `wine` for Windows artifacts. It also assumes the build tree places `ccache` or `ccache.exe` at predictable locations.

## Integration Points
- Called directly by CI jobs.
- Reused by `sources/ccache/misc/build-in-docker`.
- Consumes whatever configuration knobs CMake modules expose through `CMAKE_PARAMS`.

## Risks
Because it forwards many unquoted environment-expanded parameter lists into shell command position, malformed values can change command shape. The `SPECIAL` path assumes trusted input and a matching executable under `ci/`.

## Test/Build Signals
The strongest signal is successful `cmake --build` plus `ctest --output-on-failure`. Version printing after the build also confirms that the produced binary is runnable.
