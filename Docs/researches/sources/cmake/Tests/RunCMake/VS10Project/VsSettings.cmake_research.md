# Research: sources/cmake/Tests/RunCMake/VS10Project/VsSettings.cmake

## Purpose
This CMake fixture defines the `VsSettings` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, add_library, set_property. Notable variables/properties: CXX, SOURCE, PROPERTY, VS_SETTINGS, CONFIG, DEBUG.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: foo.cpp, VsSettings-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, add_library, set_property Local companions: foo.cpp, VsSettings-check.cmake File snapshot: enable_language(CXX) add_library(foo foo.cpp shader.hlsl) set_property(SOURCE shader.hlsl PROPERTY VS_SETTINGS "$<$<CONFIG:DEBUG>:SourceProperty1=SourceProperty1Value>") set_property(SOURCE foo.cpp PROPERTY VS_SETTINGS "$<$<CONFIG:DEBUG>:SourceProperty2=Source
