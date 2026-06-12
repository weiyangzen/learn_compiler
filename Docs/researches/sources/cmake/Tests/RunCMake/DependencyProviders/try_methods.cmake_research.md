# Research: sources/cmake/Tests/RunCMake/DependencyProviders/try_methods.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite for cmake_language(SET_DEPENDENCY_PROVIDER), provider forwarding, and find_package/FetchContent interception. Representative cases: BeforeProject, AfterProject, ProjectIncludeBefore, ProjectIncludeAfter, ToolchainFile, NoCommand.

## Important APIs/Data Structures
- Key CMake commands: `find_package`, `message`, `include`, `FetchContent_Declare`, `FetchContent_MakeAvailable`.

## Control Flow
Control flow is mostly linear: set variables, invoke CMake commands, and rely on the harness or generator to carry out the scenario.

## Dependencies
- Includes/modules: `FetchContent`.
- Depends on suite-level command patterns such as `message`, `run_cmake_with_options`, `include`, `macro`, `endmacro`, `find_package`.

## Integration Points
- Mentioned by sibling files in the same suite, especially `sources/cmake/Tests/RunCMake/DependencyProviders/FetchContentSerial.cmake`, `sources/cmake/Tests/RunCMake/DependencyProviders/FindPackage.cmake`, `sources/cmake/Tests/RunCMake/DependencyProviders/PassThroughProvider.cmake`, `sources/cmake/Tests/RunCMake/DependencyProviders/RedirectFetchContentSerial.cmake`, `sources/cmake/Tests/RunCMake/DependencyProviders/RedirectFindPackage.cmake`.
- Lives under the `DependencyProviders` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- File naming and placement show that it is part of an automated RunCMake regression path.
