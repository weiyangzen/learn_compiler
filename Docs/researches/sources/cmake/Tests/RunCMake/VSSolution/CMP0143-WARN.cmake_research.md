# Research: sources/cmake/Tests/RunCMake/VSSolution/CMP0143-WARN.cmake

## Purpose
This CMake fixture defines the `CMP0143-WARN` scenario in `VSSolution`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: add_custom_target. Notable variables/properties: none.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: CMP0143-WARN-check-sln.cmake, CMP0143-WARN-check-slnx.cmake, CMP0143-WARN-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VSSolution/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: add_custom_target Local companions: CMP0143-WARN-check-sln.cmake, CMP0143-WARN-check-slnx.cmake, CMP0143-WARN-check.cmake File snapshot: add_custom_target(TestStartup)
