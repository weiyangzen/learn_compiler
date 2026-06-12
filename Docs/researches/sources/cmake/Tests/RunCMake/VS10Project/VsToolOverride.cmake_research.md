# Research: sources/cmake/Tests/RunCMake/VS10Project/VsToolOverride.cmake

## Purpose
This CMake fixture defines the `VsToolOverride` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, set_property, add_library. Notable variables/properties: CXX, SOURCE, PROPERTY, VS_TOOL_OVERRIDE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: bar.cpp, bar.txt, foo.cpp, foo.txt, VsToolOverride-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, set_property, add_library Local companions: bar.cpp, bar.txt, foo.cpp, foo.txt, VsToolOverride-check.cmake File snapshot: enable_language(CXX) set_property(SOURCE "foo.cpp" PROPERTY VS_TOOL_OVERRIDE CustomFooCppTool) set_property(SOURCE "foo.txt" PROPERTY VS_TOOL_OVERRIDE CustomFooTxtTool) add_library(foo foo.cpp foo.txt) add_library(bar bar.cpp bar.txt)
