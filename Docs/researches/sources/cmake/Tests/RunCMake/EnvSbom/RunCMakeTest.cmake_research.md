# Research: sources/cmake/Tests/RunCMake/EnvSbom/RunCMakeTest.cmake

## Purpose
Acts as the suite driver that sequences configure/build/test cases and sets `RunCMake_*` harness variables. RunCMake suite for SBOM generation controlled through environment-driven export/install behavior. Representative cases: ${test}, ${test}-build, ${test}-install.

## Important APIs/Data Structures
- Helper entry points: `run_cmake_install`.
- Key CMake commands: `include`, `set`, `function`, `list`, `if`, `endif`, `run_cmake`, `run_cmake_command`, `endfunction`, `run_cmake_install`.
- Important state variables: `common_test_options`, `extra_options`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_INSTALL_DIR`, `RunCMake_TEST_OPTIONS`, `RunCMake_TEST_NO_CLEAN`.

## Control Flow
Control flow is organized around helper functions/macros that wrap repeated harness setup before invoking case-specific actions. Conditional branches gate generator-, policy-, or platform-specific behavior. The file hands off work to the `RunCMake` helper layer, which captures configure/build/test streams for golden-file comparison.

## Dependencies
- Includes/modules: `RunCMake`.
- Depends on suite-level command patterns such as `include`, `project`, `file`, `set`, `run_cmake_install`, `list`.

## Integration Points
- Lives under the `EnvSbom` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Driver files are high leverage: a small variable or cleanup mistake can invalidate many cases or hide suite-wide regressions.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Explicit build/test execution is present through `run_cmake_command(...)`, so the file participates in post-configure verification rather than configure-only coverage.
