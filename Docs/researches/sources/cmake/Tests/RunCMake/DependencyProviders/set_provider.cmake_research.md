# Research: sources/cmake/Tests/RunCMake/DependencyProviders/set_provider.cmake

## Purpose
Defines one focused RunCMake scenario used to provoke or validate a specific CMake behavior. RunCMake suite for cmake_language(SET_DEPENDENCY_PROVIDER), provider forwarding, and find_package/FetchContent interception. Representative cases: BeforeProject, AfterProject, ProjectIncludeBefore, ProjectIncludeAfter, ToolchainFile, NoCommand.

## Important APIs/Data Structures
- Helper entry points: `null_provider`, `find_package_provider`, `FetchContentSerial_provider`, `redirect_find_package_provider`, `redirect_FetchContentSerial_provider`, `forward_find_package`, `recurse_FetchContent`.
- Key CMake commands: `include`, `macro`, `message`, `endmacro`, `set`, `FetchContent_SetPopulated`, `FetchContent_Declare`, `FetchContent_MakeAvailable`, `find_package`, `cmake_language`.
- Important state variables: `${package_name}_FOUND`.

## Control Flow
Control flow is organized around helper functions/macros that wrap repeated harness setup before invoking case-specific actions.

## Dependencies
- Includes/modules: `FetchContent`.
- Depends on suite-level command patterns such as `message`, `run_cmake_with_options`, `include`, `macro`, `endmacro`, `find_package`.

## Integration Points
- Mentioned by sibling files in the same suite, especially `sources/cmake/Tests/RunCMake/DependencyProviders/RunCMakeTest.cmake`.
- Lives under the `DependencyProviders` RunCMake suite, so its success is mediated by the `RunCMakeTest.cmake` driver and golden-file comparisons in that folder.

## Risks
- Because these are focused regression fixtures, they intentionally under-model real projects and may miss interactions outside the targeted behavior.

## Test/Build Signals
- File naming and placement show that it is part of an automated RunCMake regression path.
