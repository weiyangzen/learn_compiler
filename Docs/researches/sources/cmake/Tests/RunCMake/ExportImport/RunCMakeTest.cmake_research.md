# Research: sources/cmake/Tests/RunCMake/ExportImport/RunCMakeTest.cmake

## Purpose
Acts as the suite driver that sequences configure/build/test cases and sets `RunCMake_*` harness variables. RunCMake suite checking target export/import fidelity for interfaces, dependencies, and metadata properties. Representative cases: ${case}-export, ${case}-export-build, ${case}-export-install, ${case}-import, ${case}-import-build.

## Important APIs/Data Structures
- Helper entry points: `run_ExportImport_test`, `run_ExportImportBuildInstall_test`.
- Key CMake commands: `cmake_minimum_required`, `include`, `function`, `set`, `if`, `endif`, `run_cmake`, `unset`, `run_cmake_command`, `run_cmake_with_options`.
- Important state variables: `RunCMake_TEST_BINARY_DIR`, `CMAKE_INSTALL_PREFIX`, `RunCMake_TEST_OPTIONS`, `RunCMake_TEST_NO_CLEAN`.
- Embedded file/fixture references: `cmake_install.cmake`.

## Control Flow
Control flow is organized around helper functions/macros that wrap repeated harness setup before invoking case-specific actions. Conditional branches gate generator-, policy-, or platform-specific behavior. The file hands off work to the `RunCMake` helper layer, which captures configure/build/test streams for golden-file comparison.

## Dependencies
- Includes/modules: `RunCMake`.
- Touches sibling fixtures or expected-output files: `cmake_install.cmake`.
- Depends on suite-level command patterns such as `install`, `set`, `add_library`, `target_link_libraries`, `find_package`, `unset`.

## Integration Points
- Lives under the `ExportImport` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Driver files are high leverage: a small variable or cleanup mistake can invalidate many cases or hide suite-wide regressions.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Explicit build/test execution is present through `run_cmake_command(...)`, so the file participates in post-configure verification rather than configure-only coverage.
- Local fixture references (cmake_install.cmake) show which generated or source artifacts the test expects to exist.
