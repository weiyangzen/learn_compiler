# Research: sources/cmake/Tests/RunCMake/UnityBuild/unitybuild_object_library.cmake

## Purpose
This CMake fixture defines the `unitybuild_object_library` scenario in `UnityBuild`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: project, set, add_library, add_executable, target_link_libraries, enable_testing, add_test. Notable variables/properties: CMAKE_UNITY_BUILD, OBJECT, STATIC, PRIVATE, NAME, COMMAND.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Dependencies are local to the containing test directory plus the standard CMake/RunCMake environment.

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: project, set, add_library, add_executable, target_link_libraries, enable_testing, add_test File snapshot: project(unitybuild_object_library C) set(CMAKE_UNITY_BUILD ON) # This tests that the variable works in addition to the property add_library(lib OBJECT func.c) add_library(other-lib STATIC func.c) add_executable(main main.c) target_link_libraries(main PRIVATE l
