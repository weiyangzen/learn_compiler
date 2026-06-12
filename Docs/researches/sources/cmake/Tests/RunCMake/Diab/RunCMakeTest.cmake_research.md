# Research: sources/cmake/Tests/RunCMake/Diab/RunCMakeTest.cmake

## Purpose
Acts as the suite driver that sequences configure/build/test cases and sets `RunCMake_*` harness variables. RunCMake compiler-coverage suite for the Diab toolchain across C, C++, assembly, and library outputs. Representative cases: ${case}, ${case}-build.

## Important APIs/Data Structures
- Helper entry points: `run_toolchain`.
- Key CMake commands: `include`, `if`, `file`, `message`, `endif`, `function`, `set`, `run_cmake_with_options`, `run_cmake_command`, `endfunction`.
- Important state variables: `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`, `c_comp`, `cxx_comp`.

## Control Flow
Control flow is organized around helper functions/macros that wrap repeated harness setup before invoking case-specific actions. Iteration is used to fan the same assertion pattern across multiple variants. Conditional branches gate generator-, policy-, or platform-specific behavior. The file hands off work to the `RunCMake` helper layer, which captures configure/build/test streams for golden-file comparison.

## Dependencies
- Includes/modules: `RunCMake`.
- Depends on suite-level command patterns such as `set`, `enable_language`, `add_executable`, `run_toolchain`, `include`, `if`.

## Integration Points
- Lives under the `Diab` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Driver files are high leverage: a small variable or cleanup mistake can invalidate many cases or hide suite-wide regressions.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Explicit build/test execution is present through `run_cmake_command(...)`, so the file participates in post-configure verification rather than configure-only coverage.
