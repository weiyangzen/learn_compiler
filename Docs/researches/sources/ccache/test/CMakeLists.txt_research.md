# Research: sources/ccache/test/CMakeLists.txt

## Purpose
This CMake file registers ccache’s shell-based integration test suites with CTest and wires in the storage helper sub-builds that those suites depend on.

## Important APIs/Data Structures
- `add_subdirectory(storage)` ensures the storage helper binaries are built as part of the test tree.
- Local function `addtest(name)` wraps `add_test` and `set_tests_properties` to standardize how each suite is launched.
- Each test is named `test.<suite>` and runs `bash ${CMAKE_SOURCE_DIR}/test/run <suite>` from the build directory.
- The environment property exports `CCACHE`, `STORAGE_TEST_HELPER`, `STORAGE_TEST_CLIENT`, and `EXIT_IF_SKIPPED=true`.
- `SKIP_RETURN_CODE 125` aligns CTest skip handling with the shell harness’s `skip_code`.

## Control Flow
Configuration begins by adding the storage test subdirectory. `addtest` then defines one CTest test per suite name listed later in the file. Most suites are unconditional; `remote_http` is gated by `HTTP_STORAGE_BACKEND`. The directory also declares `testdir` as additional clean output so stale integration artifacts are removed by CMake clean.

## Dependencies
This file depends on Bash availability, the `test/run` script, the built `ccache` target, and the helper targets `ccache-storage-test` and `storage-test-client`. The optional `remote_http` suite also depends on the `HTTP_STORAGE_BACKEND` CMake option.

## Integration Points
CTest invokes these entries, which in turn invoke the shell harness. The environment variables bridge CMake target locations into the shell tests. The storage subdirectory matters because the remote-storage suites expect helper executables to already exist.

## Risks
The test catalog is manually enumerated, so new suite scripts are not automatically added unless this file is updated. The environment string is dense and couples test behavior to target names and output paths. Because execution goes through Bash, Windows environments need a compatible shell layer.

## Test/Build Signals
This file is itself the main build signal for integration tests: successful CMake configuration should register dozens of `test.*` entries with CTest. Skip behavior is explicit via return code `125`, and `remote_http`’s conditional registration is a signal that HTTP backend support changes the test matrix.
