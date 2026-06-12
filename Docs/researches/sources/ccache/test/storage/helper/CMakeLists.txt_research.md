# Research: sources/ccache/test/storage/helper/CMakeLists.txt

## Purpose
This CMake file builds the `ccache-storage-test` helper executable used by remote-storage integration tests.

## Important APIs/Data Structures
- `add_executable(ccache-storage-test main.cpp)` defines the helper binary.
- It links `standard_settings` and `ccache_framework`.
- `EXCLUDE_FROM_ALL FALSE` keeps the helper in the default build without making it an install target.

## Control Flow
The file always defines the executable and links it against the common framework and settings targets.

## Dependencies
It depends on `main.cpp` plus project targets `standard_settings` and `ccache_framework`.

## Integration Points
`test/run` exposes the built helper path as `STORAGE_TEST_HELPER`, and storage-related test suites launch it as a subprocess that speaks the ccache storage helper protocol.

## Risks
The file is simple; the main integration risk is coupling to `ccache_framework` and the protocol implementation in `main.cpp`.

## Test/Build Signals
The helper binary being built successfully is a prerequisite for the remote storage integration suites registered in the test harness.
