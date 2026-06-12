# Research: sources/cmake/Tests/RunCMake/UseSWIG/CMP0078-WARN.cmake

## Purpose
This CMake fixture defines the `CMP0078-WARN` scenario in `UseSWIG`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: include. Notable variables/properties: CMP0078.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: CMP0078-common.cmake, CMP0078-WARN-stderr.txt, CMP0078-WARN-stdout.txt Nearest harness: `sources/cmake/Tests/RunCMake/UseSWIG/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: include Local companions: CMP0078-common.cmake, CMP0078-WARN-stderr.txt, CMP0078-WARN-stdout.txt File snapshot: include(CMP0078-common.cmake)
