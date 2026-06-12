# Research: sources/cmake/Tests/RunCMake/VS10Project/VsCharacterSet.cmake

## Purpose
This CMake fixture defines the `VsCharacterSet` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, file, if, add_compile_definitions, endif, add_library. Notable variables/properties: CXX, SET_CHARSET, WRITE, CMAKE_CURRENT_BINARY_DIR, STREQUAL.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: foo.cpp, VsCharacterSet-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, file, if, add_compile_definitions, endif, add_library Local companions: foo.cpp, VsCharacterSet-check.cmake File snapshot: enable_language(CXX) # Write value of `SET_CHARSET` for comparison later. file(WRITE "${CMAKE_CURRENT_BINARY_DIR}/set_charset.txt" "${SET_CHARSET}") # Set macro which determines the character-set. if("${SET_CHARSET}" STREQUAL "MultiByte") add_compile_definitio
