# Research: sources/cmake/Tests/RunCMake/VerifyHeaderSets/VerifyInterfaceHeaderSets-CMP0209-OLD.cmake

## Purpose
This CMake fixture defines the `VerifyInterfaceHeaderSets-CMP0209-OLD` scenario in `VerifyHeaderSets`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: cmake_policy, include. Notable variables/properties: SET, CMP0209, OLD.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: VerifyInterfaceHeaderSets-CMP0209.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VerifyHeaderSets/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: cmake_policy, include Local companions: VerifyInterfaceHeaderSets-CMP0209.cmake File snapshot: cmake_policy(SET CMP0209 OLD) include(VerifyInterfaceHeaderSets-CMP0209.cmake)
