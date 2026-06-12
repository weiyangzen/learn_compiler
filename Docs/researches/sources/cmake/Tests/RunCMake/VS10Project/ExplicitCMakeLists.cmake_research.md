# Research: sources/cmake/Tests/RunCMake/VS10Project/ExplicitCMakeLists.cmake

## Purpose
This CMake fixture defines the `ExplicitCMakeLists` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set, enable_language, add_executable. Notable variables/properties: CMAKE_CONFIGURATION_TYPES, CXX, CMAKE_CURRENT_SOURCE_DIR.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: CMakeLists.txt, foo.cpp, ExplicitCMakeLists-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set, enable_language, add_executable Local companions: CMakeLists.txt, foo.cpp, ExplicitCMakeLists-check.cmake File snapshot: set(CMAKE_CONFIGURATION_TYPES Debug) enable_language(CXX) add_executable(foo foo.cpp ${CMAKE_CURRENT_SOURCE_DIR}/CMakeLists.txt)
