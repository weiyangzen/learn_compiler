# Research: sources/cmake/Tests/RunCMake/VerifyHeaderSets/VerifyInterfaceHeaderSetsObjC.cmake

## Purpose
This CMake fixture defines the `VerifyInterfaceHeaderSetsObjC` scenario in `VerifyHeaderSets`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: cmake_policy, enable_language, add_library, target_sources, target_compile_definitions. Notable variables/properties: SET, CMP0209, NEW, CXX, OBJC, OBJCXX, STATIC, INTERFACE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: lang_test.h, lib.mm Nearest harness: `sources/cmake/Tests/RunCMake/VerifyHeaderSets/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: cmake_policy, enable_language, add_library, target_sources, target_compile_definitions Local companions: lang_test.h, lib.mm File snapshot: cmake_policy(SET CMP0209 NEW) enable_language(C CXX OBJC OBJCXX) add_library(lang_test_objc STATIC lib.m) target_sources(lang_test_objc INTERFACE FILE_SET HEADERS FILES lang_test.h) target_compile_definitions(lang_test_objc INTERFACE EXPECT_OBJC) # OBJC + OBJC
