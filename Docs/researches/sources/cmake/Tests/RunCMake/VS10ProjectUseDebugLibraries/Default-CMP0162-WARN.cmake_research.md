# Research: sources/cmake/Tests/RunCMake/VS10ProjectUseDebugLibraries/Default-CMP0162-WARN.cmake

## Purpose
This CMake fixture defines the `Default-CMP0162-WARN` scenario in `VS10ProjectUseDebugLibraries`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: include. Notable variables/properties: CMP0162.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: Default-common.cmake, Default-CMP0162-WARN-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10ProjectUseDebugLibraries/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: include Local companions: Default-common.cmake, Default-CMP0162-WARN-check.cmake File snapshot: # Leave CMP0162 unset. include(Default-common.cmake)
