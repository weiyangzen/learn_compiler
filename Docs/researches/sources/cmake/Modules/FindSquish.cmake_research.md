# Research: sources/cmake/Modules/FindSquish.cmake

## Purpose
`FindSquish.cmake` discovers a Squish GUI-testing installation and then defines helper commands that register Squish-driven tests with CTest. It supports both the older Squish 3 workflow and the Squish 4+ runner/server workflow.

## Important APIs/data structures
- `SQUISH_INSTALL_DIR`, `SQUISH_CLIENT_EXECUTABLE`, and `SQUISH_SERVER_EXECUTABLE` are the central discovery variables.
- `Squish_VERSION` and legacy `SQUISH_VERSION_*` values are parsed from `squishrunner --version`.
- Command surface includes `squish_v3_add_test`, `squish_v4_add_test`, and dispatching macro `squish_add_test`.
- `_SQUISH_MODULE_DIR` points to the directory containing `SquishTestScript.cmake`, which all registered tests execute through `cmake -P`.

## Control flow
If the installation directory is not preset, the module derives candidate roots from the current `PATH` and the `SQUISH_INSTALL_DIR` environment variable, then searches for a directory containing `bin/squishrunner`. Once the install root is known, it finds `squishrunner` and `squishserver`, parses the version from `squishrunner --version`, and finalizes package detection with `find_package_handle_standard_args`. It then defines test-registration macros: `squish_v3_add_test` directly forwards AUT path and environment information, while `squish_v4_add_test` parses keyword arguments, validates suite and test paths, and registers a `cmake -P SquishTestScript.cmake` invocation. `squish_add_test` dispatches between v3 and v4 based on the detected major version.

## Dependencies
- Uses `file(TO_CMAKE_PATH)`, `find_path`, `find_program`, `execute_process`, and `FindPackageHandleStandardArgs`.
- Depends on `add_test`, `set_tests_properties`, and external script `SquishTestScript.cmake`.
- References `QT_LIBRARY_DIR` when preparing test script arguments, so it loosely integrates with Qt-based AUT environments.

## Integration points
- Main integration surface is the command API for adding CTest entries backed by Squish.
- Callers can provide AUT targets, test-suite paths, pre/post commands, and wrapper/environment strings depending on Squish version.
- Generated tests run through `cmake -P` rather than calling Squish tools directly, which centralizes orchestration in `SquishTestScript.cmake`.

## Risks
- The installation-root search is heuristic and derived partly from `PATH`, so unusual installation layouts can be missed.
- `squish_v4_add_test` passes through some variables (`envVars`, `testWrapper`) that are not parsed in that function, which suggests legacy coupling and potential confusion.
- The module assumes the runtime contract of `SquishTestScript.cmake`; if that script changes incompatibly, test registration may still configure successfully but fail at execution time.

## Test/build signals
- `squishrunner --version` is the main health and version signal.
- Existence checks on the suite directory and requested test case provide configuration-time validation before tests are registered.
- The registered CTest entries use fail-regular-expression patterns, making Squish output content part of the execution-time signal path.
