# Research: sources/cmake/Tests/RunCMake/VSSolution/PrePost.cmake

## Purpose
This CMake fixture defines the `PrePost` scenario in `VSSolution`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set_directory_properties. Notable variables/properties: PROPERTIES.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: PrePost-check-sln.cmake, PrePost-check-slnx.cmake, PrePost-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VSSolution/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set_directory_properties Local companions: PrePost-check-sln.cmake, PrePost-check-slnx.cmake, PrePost-check.cmake File snapshot: set_directory_properties(PROPERTIES VS_GLOBAL_SECTION_POST_Postsec Key1=Value2 VS_GLOBAL_SECTION_PRE_Presec "Key1=Value1;Key2= Value with some spaces" VS_GLOBAL_SECTION_POST_Emptysec "")
