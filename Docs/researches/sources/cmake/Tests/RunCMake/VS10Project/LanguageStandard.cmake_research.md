# Research: sources/cmake/Tests/RunCMake/VS10Project/LanguageStandard.cmake

## Purpose
This CMake fixture defines the `LanguageStandard` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, add_library, target_compile_features. Notable variables/properties: CXX, PRIVATE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: empty.c, empty.cxx, LanguageStandard-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, add_library, target_compile_features Local companions: empty.c, empty.cxx, LanguageStandard-check.cmake File snapshot: enable_language(C) enable_language(CXX) add_library(foo empty.c empty.cxx) target_compile_features(foo PRIVATE c_std_11 cxx_std_17)
