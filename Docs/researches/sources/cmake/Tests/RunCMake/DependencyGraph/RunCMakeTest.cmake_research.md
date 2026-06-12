# Research: sources/cmake/Tests/RunCMake/DependencyGraph/RunCMakeTest.cmake

## Purpose
Acts as the suite driver that sequences configure/build/test cases and sets `RunCMake_*` harness variables. RunCMake suite validating dependency-graph pruning, optimization toggles, and runtime target materialization. Representative cases: ${name}, ${name}-build, Property.

## Important APIs/Data Structures
- Helper entry points: `check_files`, `run_cmake_build`, `run_optimize_test`.
- Key CMake commands: `include`, `function`, `set`, `foreach`, `get_filename_component`, `list`, `endforeach`, `file`, `if`, `endif`.
- Important state variables: `expected`, `actual`, `RunCMake_TEST_FAILED`, `RunCMake_TEST_NO_CLEAN`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_OPTIONS`.

## Control Flow
Control flow is organized around helper functions/macros that wrap repeated harness setup before invoking case-specific actions. Iteration is used to fan the same assertion pattern across multiple variants. Conditional branches gate generator-, policy-, or platform-specific behavior. The file hands off work to the `RunCMake` helper layer, which captures configure/build/test streams for golden-file comparison.

## Dependencies
- Includes/modules: `RunCMake`.
- Depends on suite-level command patterns such as `include`, `set`, `add_library`, `if`, `endif`, `check_files`.

## Integration Points
- Lives under the `DependencyGraph` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Driver files are high leverage: a small variable or cleanup mistake can invalidate many cases or hide suite-wide regressions.
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Explicit build/test execution is present through `run_cmake_command(...)`, so the file participates in post-configure verification rather than configure-only coverage.
