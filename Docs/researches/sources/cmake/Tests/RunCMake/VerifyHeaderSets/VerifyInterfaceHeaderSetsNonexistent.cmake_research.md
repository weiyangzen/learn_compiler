# Research: sources/cmake/Tests/RunCMake/VerifyHeaderSets/VerifyInterfaceHeaderSetsNonexistent.cmake

## Purpose
This CMake fixture defines the `VerifyInterfaceHeaderSetsNonexistent` scenario in `VerifyHeaderSets`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, add_library, target_sources, set_property. Notable variables/properties: STATIC, INTERFACE, FILE_SET, TYPE, HEADERS, FILES, TARGET, PROPERTY.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: a.h, lib.c, VerifyInterfaceHeaderSetsNonexistent-result.txt, VerifyInterfaceHeaderSetsNonexistent-stderr.txt Nearest harness: `sources/cmake/Tests/RunCMake/VerifyHeaderSets/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, add_library, target_sources, set_property Local companions: a.h, lib.c, VerifyInterfaceHeaderSetsNonexistent-result.txt, VerifyInterfaceHeaderSetsNonexistent-stderr.txt File snapshot: enable_language(C) add_library(nonexistent STATIC lib.c) target_sources(nonexistent INTERFACE FILE_SET a TYPE HEADERS FILES a.h) set_property(TARGET nonexistent PROPERTY INTERFACE_HEADER_SETS_TO_VERIFY "a;c;b")
