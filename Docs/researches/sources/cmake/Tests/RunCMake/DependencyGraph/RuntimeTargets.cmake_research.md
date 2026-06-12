# Research: sources/cmake/Tests/RunCMake/DependencyGraph/RuntimeTargets.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite validating dependency-graph pruning, optimization toggles, and runtime target materialization. Representative cases: ${name}, ${name}-build, Property.

## Important APIs/Data Structures
- Key CMake commands: `enable_language`, `set`, `add_library`, `target_link_libraries`, `set_target_properties`.
- Important state variables: `CMAKE_OPTIMIZE_DEPENDENCIES`.
- Embedded file/fixture references: `mylib.c`, `neverbuild.c`, `top.c`, `middle.c`, `bottom.c`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Touches sibling fixtures or expected-output files: `mylib.c`, `neverbuild.c`, `top.c`, `middle.c`, `bottom.c`.
- Depends on suite-level command patterns such as `include`, `set`, `add_library`, `if`, `endif`, `check_files`.

## Integration Points
- Lives under the `DependencyGraph` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- Local fixture references (mylib.c, neverbuild.c, top.c, middle.c) show which generated or source artifacts the test expects to exist.
