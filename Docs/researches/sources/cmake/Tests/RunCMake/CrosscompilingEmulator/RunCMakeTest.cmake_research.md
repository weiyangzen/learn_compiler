# Research: sources/cmake/Tests/RunCMake/CrosscompilingEmulator/RunCMakeTest.cmake

## Purpose
Acts as the suite driver that sequences configure/build/test cases and sets `RunCMake_*` harness variables. RunCMake suite for CMAKE_CROSSCOMPILING_EMULATOR behavior in add_test(), custom commands/targets, and try_run(). Representative cases: CrosscompilingEmulatorProperty, TryRun, ${case}, ${case}-build, ${case}-test, EnvCrossCompilingEmulator.

## Important APIs/Data Structures
- Helper entry points: `run_AddTest`, `CustomCommandGenerator_run_and_build`, `run_EnvCrossCompilingEmulator`.
- Key CMake commands: `include`, `set`, `run_cmake`, `function`, `unset`, `run_cmake_command`, `endfunction`, `run_AddTest`, `file`, `CustomCommandGenerator_run_and_build`.
- Important state variables: `RunCMake_TEST_OPTIONS`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_OUTPUT_MERGE`, `ENV{CMAKE_CROSSCOMPILING_EMULATOR}`.

## Control Flow
Control flow is organized around helper functions/macros that wrap repeated harness setup before invoking case-specific actions. The file hands off work to the `RunCMake` helper layer, which captures configure/build/test streams for golden-file comparison.

## Dependencies
- Includes/modules: `RunCMake`.
- Depends on suite-level command patterns such as `set`, `if`, `endif`, `add_executable`, `return`, `add_test`.

## Integration Points
- Lives under the `CrosscompilingEmulator` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Driver files are high leverage: a small variable or cleanup mistake can invalidate many cases or hide suite-wide regressions.
- Timing and environment sensitivity can make failures intermittent or host-dependent.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Explicit build/test execution is present through `run_cmake_command(...)`, so the file participates in post-configure verification rather than configure-only coverage.
