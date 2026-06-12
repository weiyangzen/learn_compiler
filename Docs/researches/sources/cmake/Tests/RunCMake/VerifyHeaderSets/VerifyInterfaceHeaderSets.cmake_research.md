# Research: sources/cmake/Tests/RunCMake/VerifyHeaderSets/VerifyInterfaceHeaderSets.cmake

## Purpose
This CMake fixture defines the `VerifyInterfaceHeaderSets` scenario in `VerifyHeaderSets`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: cmake_policy, enable_language, add_compile_definitions, set_property, add_library, target_sources, add_executable, target_compile_definitions, if, endif. Notable variables/properties: SET, CMP0209, NEW, CXX, TEST_ADD_COMPILE_DEFINITIONS, SOURCE, PROPERTY, LANGUAGE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: a.h, debug.h, error.h, lang_test.h, lib.c, lib.cxx, main.c, release.h, skip_linting.h, skip_linting2.h, VerifyInterfaceHeaderSets-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VerifyHeaderSets/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: cmake_policy, enable_language, add_compile_definitions, set_property, add_library, target_sources, add_executable, target_compile_definitions Local companions: a.h, debug.h, error.h, lang_test.h, lib.c, lib.cxx, main.c, release.h File snapshot: cmake_policy(SET CMP0209 NEW) enable_language(C CXX) add_compile_definitions(TEST_ADD_COMPILE_DEFINITIONS) set_property(SOURCE a.h PROPERTY LANGUAGE C) set_property(SOURCE dir/c.h PROPERTY LANGUAGE C) set_property(SOURCE dir/cxx.h PROPERTY LANGUAGE CXX) add_li
