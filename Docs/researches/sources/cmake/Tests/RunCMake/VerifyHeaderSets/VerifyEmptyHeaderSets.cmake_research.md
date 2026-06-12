# Research: sources/cmake/Tests/RunCMake/VerifyHeaderSets/VerifyEmptyHeaderSets.cmake

## Purpose
This CMake fixture defines the `VerifyEmptyHeaderSets` scenario in `VerifyHeaderSets`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, add_library, set_property. Notable variables/properties: VERIFY_INTERFACE_HEADER_SETS, STATIC, TARGET, PROPERTY, VERIFY_PRIVATE_HEADER_SETS.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: lib.c Nearest harness: `sources/cmake/Tests/RunCMake/VerifyHeaderSets/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, add_library, set_property Local companions: lib.c File snapshot: enable_language(C) # Target with VERIFY_INTERFACE_HEADER_SETS ON but no interface file sets add_library(empty_iface STATIC lib.c) set_property(TARGET empty_iface PROPERTY VERIFY_INTERFACE_HEADER_SETS ON) # Target with VERIFY_PRIVATE_HEADER_SETS ON but no priva
