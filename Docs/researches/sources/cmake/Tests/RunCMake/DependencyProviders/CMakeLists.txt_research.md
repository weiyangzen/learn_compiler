# Research: sources/cmake/Tests/RunCMake/DependencyProviders/CMakeLists.txt

## Purpose
Provides the minimal project entry point or fixture target graph consumed by the suite. RunCMake suite for cmake_language(SET_DEPENDENCY_PROVIDER), provider forwarding, and find_package/FetchContent interception. Representative cases: BeforeProject, AfterProject, ProjectIncludeBefore, ProjectIncludeAfter, ToolchainFile, NoCommand.

## Important APIs/Data Structures
- Key CMake commands: `cmake_minimum_required`, `if`, `include`, `endif`, `project`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario. Conditional branches gate generator-, policy-, or platform-specific behavior.

## Dependencies
- Includes/modules: `"${include_before_project}"`, `"${include_after_project}"`, `${RunCMake_TEST}.cmake OPTIONAL`.
- Depends on suite-level command patterns such as `message`, `run_cmake_with_options`, `include`, `macro`, `endmacro`, `find_package`.

## Integration Points
- Lives under the `DependencyProviders` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- As a fixture `CMakeLists.txt`, it is the project that the suite configures or builds to surface the targeted behavior.
