# Research: sources/cmake/Tests/RunCMake/VerifyHeaderSets/VerifyInterfaceHeaderSets-CMP0209-WARN.cmake

## Purpose
This CMake fixture defines the `VerifyInterfaceHeaderSets-CMP0209-WARN` scenario in `VerifyHeaderSets`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: include. Notable variables/properties: CMP0209.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: VerifyInterfaceHeaderSets-CMP0209.cmake, VerifyInterfaceHeaderSets-CMP0209-WARN-stderr.txt Nearest harness: `sources/cmake/Tests/RunCMake/VerifyHeaderSets/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: include Local companions: VerifyInterfaceHeaderSets-CMP0209.cmake, VerifyInterfaceHeaderSets-CMP0209-WARN-stderr.txt File snapshot: include(VerifyInterfaceHeaderSets-CMP0209.cmake)
