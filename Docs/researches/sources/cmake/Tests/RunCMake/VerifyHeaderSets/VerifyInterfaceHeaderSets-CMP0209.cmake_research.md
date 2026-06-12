# Research: sources/cmake/Tests/RunCMake/VerifyHeaderSets/VerifyInterfaceHeaderSets-CMP0209.cmake

## Purpose
This CMake fixture defines the `VerifyInterfaceHeaderSets-CMP0209` scenario in `VerifyHeaderSets`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, add_compile_definitions, set_property, set, add_executable, target_sources. Notable variables/properties: CXX, TEST_ADD_COMPILE_DEFINITIONS, SOURCE, PROPERTY, LANGUAGE, CMAKE_VERIFY_INTERFACE_HEADER_SETS, INTERFACE, FILE_SET.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: a.h, main.c Nearest harness: `sources/cmake/Tests/RunCMake/VerifyHeaderSets/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, add_compile_definitions, set_property, set, add_executable, target_sources Local companions: a.h, main.c File snapshot: enable_language(C CXX) add_compile_definitions(TEST_ADD_COMPILE_DEFINITIONS) set_property(SOURCE a.h PROPERTY LANGUAGE C) set_property(SOURCE dir/c.h PROPERTY LANGUAGE C) set_property(SOURCE dir/cxx.h PROPERTY LANGUAGE CXX) set(CMAKE_VERIFY_INTERFACE_HEADER_SE
