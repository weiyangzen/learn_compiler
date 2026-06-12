# Research: sources/ccache/test/storage/client/CMakeLists.txt

## Purpose
This CMake file builds the `storage-test-client` executable used to drive storage helper integration tests.

## Important APIs/Data Structures
- `add_executable(storage-test-client main.cpp)` defines the client binary.
- `target_link_libraries(... PRIVATE standard_settings ccache_framework)` links it against common project settings and the ccache framework library.
- `set_target_properties(... EXCLUDE_FROM_ALL FALSE)` ensures it is built by default but not installed.

## Control Flow
The file unconditionally defines the executable, links its dependencies, and marks it as part of the default build.

## Dependencies
It depends on `main.cpp` plus project targets `standard_settings` and `ccache_framework`.

## Integration Points
`test/run` exports this binary path as `STORAGE_TEST_CLIENT`, and storage-related shell suites use it to talk to the helper process over the storage helper protocol.

## Risks
Because the client links `ccache_framework`, API changes in the storage client library can break this fixture build. Otherwise the file is straightforward.

## Test/Build Signals
The build signal is creation of the `storage-test-client` executable. That binary is then consumed directly by integration tests.
