# Research: sources/cmake/Tests/RunCMake/VerifyHeaderSets/AllVerifyInterfaceHeaderSets.cmake

## Purpose
This CMake fixture defines the `AllVerifyInterfaceHeaderSets` scenario in `VerifyHeaderSets`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, add_subdirectory. Notable variables/properties: none.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Nearest harness: `sources/cmake/Tests/RunCMake/VerifyHeaderSets/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, add_subdirectory File snapshot: enable_language(C) add_subdirectory(dir1) add_subdirectory(dir2)
