# Research: sources/cmake/Tests/RunCMake/VS10Project/SourceGroupTreeCMakeLists.cmake

## Purpose
This CMake fixture defines the `SourceGroupTreeCMakeLists` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set, source_group, file, if, add_custom_command, else, endif, add_custom_target. Notable variables/properties: CMAKE_CONFIGURATION_TYPES, SRC_FILES, CMAKE_CURRENT_SOURCE_DIR, TREE, FILES, GENERATED_SRC_FILES, CMAKE_CURRENT_BINARY_DIR, MAKE_DIRECTORY.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: bar.cpp, foo.cpp, SourceGroupTreeCMakeLists-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set, source_group, file, if, add_custom_command, else, endif, add_custom_target Local companions: bar.cpp, foo.cpp, SourceGroupTreeCMakeLists-check.cmake File snapshot: set(CMAKE_CONFIGURATION_TYPES Debug) # Test regular tree grouping. set(SRC_FILES ${CMAKE_CURRENT_SOURCE_DIR}/Dir/foo.cpp ${CMAKE_CURRENT_SOURCE_DIR}/Dir/DirNested/foo_nested.cpp ) source_group(TREE ${CMAKE_CURRENT_SOURCE_DIR} FILES ${SRC_FILES}) # Test files t
