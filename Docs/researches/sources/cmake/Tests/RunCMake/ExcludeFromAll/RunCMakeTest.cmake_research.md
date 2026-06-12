# Research: sources/cmake/Tests/RunCMake/ExcludeFromAll/RunCMakeTest.cmake

## Purpose
Acts as the suite driver that sequences configure/build/test cases and sets `RunCMake_*` harness variables. RunCMake suite checking EXCLUDE_FROM_ALL semantics and generator constraints. Representative cases: ${case}, ${case}-build, error-on-mixed-config.

## Important APIs/Data Structures
- Helper entry points: `run_single_config_test`.
- Key CMake commands: `include`, `function`, `set`, `message`, `run_cmake_with_options`, `run_cmake_command`, `endfunction`, `run_single_config_test`, `if`, `run_cmake`.
- Important state variables: `case`, `full_case_name`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`.

## Control Flow
Control flow is organized around helper functions/macros that wrap repeated harness setup before invoking case-specific actions. Conditional branches gate generator-, policy-, or platform-specific behavior. The file hands off work to the `RunCMake` helper layer, which captures configure/build/test streams for golden-file comparison.

## Dependencies
- Includes/modules: `RunCMake`, `${RunCMake_TEST_BINARY_DIR}/target_files_${config}.cmake`.
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `message`, `run_single_config_test`, `include`.

## Integration Points
- Lives under the `ExcludeFromAll` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Driver files are high leverage: a small variable or cleanup mistake can invalidate many cases or hide suite-wide regressions.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Explicit build/test execution is present through `run_cmake_command(...)`, so the file participates in post-configure verification rather than configure-only coverage.
