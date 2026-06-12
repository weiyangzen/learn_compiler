# Research: sources/cmake/Tests/RunCMake/DependencyGraph/OptimizeCommon.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite validating dependency-graph pruning, optimization toggles, and runtime target materialization. Representative cases: ${name}, ${name}-build, Property.

## Important APIs/Data Structures
- Key CMake commands: `enable_language`, `set`, `add_library`, `add_custom_command`, `target_link_libraries`, `if`, `set_target_properties`, `endif`, `include`, `write_targets`.
- Important state variables: `CMAKE_ARCHIVE_OUTPUT_DIRECTORY`, `CMAKE_LIBRARY_OUTPUT_DIRECTORY`, `CMAKE_RUNTIME_OUTPUT_DIRECTORY`.
- Embedded file/fixture references: `mylib.c`, `mylibcc.c`, `/mylib.c`, `/mylibcc.c`, `WriteTargets.cmake`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Includes/modules: `WriteTargets.cmake`.
- Touches sibling fixtures or expected-output files: `mylib.c`, `mylibcc.c`, `/mylib.c`, `/mylibcc.c`, `WriteTargets.cmake`.
- Depends on suite-level command patterns such as `include`, `set`, `add_library`, `if`, `endif`, `check_files`.

## Integration Points
- Mentioned by sibling files in the same suite, especially `sources/cmake/Tests/RunCMake/DependencyGraph/OptimizeShared-both.cmake`, `sources/cmake/Tests/RunCMake/DependencyGraph/OptimizeShared-middle.cmake`, `sources/cmake/Tests/RunCMake/DependencyGraph/OptimizeShared-none.cmake`, `sources/cmake/Tests/RunCMake/DependencyGraph/OptimizeShared-top.cmake`, `sources/cmake/Tests/RunCMake/DependencyGraph/OptimizeStatic-both.cmake`.
- Lives under the `DependencyGraph` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (mylib.c, mylibcc.c, /mylib.c, /mylibcc.c) show which generated or source artifacts the test expects to exist.
