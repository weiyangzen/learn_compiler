# Research: sources/cmake/Tests/CMakeInstall.cmake

## Purpose
Defines an opt-in test path that installs the built CMake tree into a dedicated test prefix and registers a `CMake.Install` test.

## Important APIs/Data Structures
- CMake cache option `CMake_TEST_INSTALL`.
- Installation variables `CMAKE_SKIP_INSTALL_ALL_DEPENDENCY`, `CMAKE_INSTALL_PREFIX`, `CMake_TEST_INSTALL_PREFIX`, `CMake_TEST_INSTALL_CONFIG`.
- Test registration with `add_test()` and `set_tests_properties()`.

## Control Flow
- Enables the option by default on dashboard runs (`DASHBOARD_TEST_FROM_CTEST`).
- When enabled, reroutes installation to `${CMake_BINARY_DIR}/Tests/CMakeInstall`, detects multi-config generators, and builds the correct `--config` argument.
- Registers `CMake.Install` to invoke `cmake --build . --target install`.
- Marks the test `RUN_SERIAL` to avoid overlap with other tests.
- When disabled, clears `CMake_TEST_INSTALL_PREFIX`.

## Dependencies
- Uses core CMake generator properties and version checks.
- Assumes a build tree with an `install` target.

## Integration Points
- Influences downstream tests that may want to inspect an installed CMake tree rather than the build-tree tools.
- The generated `CMake_TEST_INSTALL_PREFIX` is the shared handoff path for install-related dashboard logic.

## Risks
- Multi-config detection contains compatibility logic for pre-3.9 behavior, which is a source of subtle generator differences.
- The script notes that broader dependency wiring between this install test and the rest of the suite is still incomplete.

## Test/Build Signals
- Adds a named CTest entry only when the option is on.
- Serial execution and no-build install dependency skipping show it is intended as infrastructure validation, not feature coverage.
