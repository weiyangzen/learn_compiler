# Research: sources/cmake/Tests/RunCMake/VSSolution/StartupProject.cmake

## Purpose
This CMake fixture defines the `StartupProject` scenario in `VSSolution`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: add_custom_target, set_property. Notable variables/properties: DIRECTORY, PROPERTY, VS_STARTUP_PROJECT.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: StartupProject-check-sln.cmake, StartupProject-check-slnx.cmake, StartupProject-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VSSolution/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: add_custom_target, set_property Local companions: StartupProject-check-sln.cmake, StartupProject-check-slnx.cmake, StartupProject-check.cmake File snapshot: add_custom_target(TestStartup) set_property(DIRECTORY PROPERTY VS_STARTUP_PROJECT "TestStartup")
