# Research: sources/cmake/Tests/RunCMake/Cpplint/RunCMakeTest.cmake

## Purpose
Acts as the suite driver that sequences configure/build/test cases and sets `RunCMake_*` harness variables. RunCMake regression suite for CMAKE_<LANG>_CPPLINT integration, emitted diagnostics, and failure propagation. Representative cases: ${lang}, ${lang}-Build.

## Important APIs/Data Structures
- Helper entry points: `run_cpplint`.
- Key CMake commands: `include`, `set`, `function`, `file`, `run_cmake`, `run_cmake_command`, `endfunction`, `run_cpplint`, `if`, `endif`.
- Important state variables: `RunCMake_TEST_OPTIONS`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_OUTPUT_MERGE`.

## Control Flow
Control flow is organized around helper functions/macros that wrap repeated harness setup before invoking case-specific actions. Conditional branches gate generator-, policy-, or platform-specific behavior. The file hands off work to the `RunCMake` helper layer, which captures configure/build/test streams for golden-file comparison.

## Dependencies
- Includes/modules: `RunCMake`.
- Depends on suite-level command patterns such as `set`, `include`, `run_cpplint`, `enable_language`, `add_executable`, `file`.

## Integration Points
- Lives under the `Cpplint` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Driver files are high leverage: a small variable or cleanup mistake can invalidate many cases or hide suite-wide regressions.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Explicit build/test execution is present through `run_cmake_command(...)`, so the file participates in post-configure verification rather than configure-only coverage.
