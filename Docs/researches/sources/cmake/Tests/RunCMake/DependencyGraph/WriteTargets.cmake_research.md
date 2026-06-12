# Research: sources/cmake/Tests/RunCMake/DependencyGraph/WriteTargets.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite validating dependency-graph pruning, optimization toggles, and runtime target materialization. Representative cases: ${name}, ${name}-build, Property.

## Important APIs/Data Structures
- Helper entry points: `write_targets`.
- Key CMake commands: `function`, `set`, `get_property`, `foreach`, `if`, `string`, `elseif`, `endif`, `endforeach`, `file`.
- Important state variables: `_input`, `${_t}_TARGET_FILE`, `${_t}_TARGET_LINKER_FILE`.
- Embedded file/fixture references: `target_files.cmake`.

## Control Flow
Control flow is organized around helper functions/macros that wrap repeated harness setup before invoking case-specific actions. Iteration is used to fan the same assertion pattern across multiple variants. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Touches sibling fixtures or expected-output files: `target_files.cmake`.
- Depends on suite-level command patterns such as `include`, `set`, `add_library`, `if`, `endif`, `check_files`.

## Integration Points
- Mentioned by sibling files in the same suite, especially `sources/cmake/Tests/RunCMake/DependencyGraph/OptimizeCommon.cmake`, `sources/cmake/Tests/RunCMake/DependencyGraph/OptimizeFortranCommon.cmake`.
- Lives under the `DependencyGraph` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (target_files.cmake) show which generated or source artifacts the test expects to exist.
