# Research: sources/cmake/Tests/RunCMake/VSSolution/MorePost.cmake

## Purpose
This CMake fixture defines the `MorePost` scenario in `VSSolution`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set_property. Notable variables/properties: DIRECTORY, PROPERTY.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: MorePost-check-sln.cmake, MorePost-check-slnx.cmake, MorePost-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VSSolution/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set_property Local companions: MorePost-check-sln.cmake, MorePost-check-slnx.cmake, MorePost-check.cmake File snapshot: set_property(DIRECTORY PROPERTY VS_GLOBAL_SECTION_POST_TestSec2 Key1=Value1 "Key2=Value with spaces") set_property(DIRECTORY PROPERTY VS_GLOBAL_SECTION_POST_TestSec4 Key6=Value1 "Key7=Value with spaces" "Key8 =ValueWithoutSpaces")
