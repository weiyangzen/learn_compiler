# Research: sources/cmake/Tests/RunCMake/VS10Project/VsTargetsFileReferences.cmake

## Purpose
This CMake fixture defines the `VsTargetsFileReferences` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, add_library, target_link_libraries, add_executable. Notable variables/properties: CXX, CMAKE_BINARY_DIR.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: bar.cpp, baz.cpp, foo.cpp, VsTargetsFileReferences-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, add_library, target_link_libraries, add_executable Local companions: bar.cpp, baz.cpp, foo.cpp, VsTargetsFileReferences-check.cmake File snapshot: enable_language(CXX) add_library(foo foo.cpp) target_link_libraries(foo ${CMAKE_BINARY_DIR}/xyzzy.targets) add_library(bar bar.cpp) target_link_libraries(bar foo ${CMAKE_BINARY_DIR}/waldo.targets) add_executable(baz baz.cpp) target_link_libraries(baz bar)
