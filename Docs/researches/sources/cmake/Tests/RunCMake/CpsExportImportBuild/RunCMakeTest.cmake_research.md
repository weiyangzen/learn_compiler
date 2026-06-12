# Research: sources/cmake/Tests/RunCMake/CpsExportImportBuild/RunCMakeTest.cmake

## Purpose
Acts as the suite driver that sequences configure/build/test cases and sets `RunCMake_*` harness variables. RunCMake scenario exercising export(PACKAGE_INFO) and CPS-style build-tree export/import wiring. Representative cases: ${test}, ${test}-build.

## Important APIs/Data Structures
- Helper entry points: `build_project`.
- Key CMake commands: `include`, `function`, `set`, `if`, `list`, `endif`, `run_cmake`, `run_cmake_command`, `endfunction`, `build_project`.
- Important state variables: `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_BINARY_DIR`.

## Control Flow
Control flow is organized around helper functions/macros that wrap repeated harness setup before invoking case-specific actions. Conditional branches gate generator-, policy-, or platform-specific behavior. The file hands off work to the `RunCMake` helper layer, which captures configure/build/test streams for golden-file comparison.

## Dependencies
- Includes/modules: `RunCMake`.
- Depends on suite-level command patterns such as `set`, `project`, `install`, `include`, `build_project`, `target_link_libraries`.

## Integration Points
- Lives under the `CpsExportImportBuild` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Driver files are high leverage: a small variable or cleanup mistake can invalidate many cases or hide suite-wide regressions.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Explicit build/test execution is present through `run_cmake_command(...)`, so the file participates in post-configure verification rather than configure-only coverage.
