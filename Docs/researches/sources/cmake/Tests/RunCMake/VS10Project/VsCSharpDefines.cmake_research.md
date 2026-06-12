# Research: sources/cmake/Tests/RunCMake/VS10Project/VsCSharpDefines.cmake

## Purpose
This CMake fixture defines the `VsCSharpDefines` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, add_library, set_target_properties, target_compile_definitions. Notable variables/properties: SHARED, PROPERTIES, LINKER_LANGUAGE, PUBLIC, MY_FOO_DEFINE, MY_BAR_ASSIGNMENT, CONFIG, DEFINE_ONLY_FOR_DEBUG.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: VsCSharpDefines-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, add_library, set_target_properties, target_compile_definitions Local companions: VsCSharpDefines-check.cmake File snapshot: enable_language(CSharp) add_library(foo SHARED foo.cs) set_target_properties(foo PROPERTIES LINKER_LANGUAGE CSharp) # Issue 18698 target_compile_definitions( foo PUBLIC MY_FOO_DEFINE "MY_BAR_ASSIGNMENT=bar" $<$<CONFIG:Debug>:DEFINE_ONLY_FOR_DEBUG> $<$<CONFIG:R
