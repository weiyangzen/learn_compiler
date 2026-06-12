# Research: sources/cmake/Tests/RunCMake/VS10Project/SourceGroupCMakeLists.cmake

## Purpose
This CMake fixture defines the `SourceGroupCMakeLists` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set, add_custom_target, source_group. Notable variables/properties: CMAKE_CONFIGURATION_TYPES, FILES.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: CMakeLists.txt, SourceGroupCMakeLists-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set, add_custom_target, source_group Local companions: CMakeLists.txt, SourceGroupCMakeLists-check.cmake File snapshot: set(CMAKE_CONFIGURATION_TYPES Debug) add_custom_target(foo) source_group("CMakeListsSourceGroup" FILES CMakeLists.txt)
