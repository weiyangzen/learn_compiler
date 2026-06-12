# Research: sources/cmake/Tests/RunCMake/VS10Project/VsCsharpSourceGroup.cmake

## Purpose
This CMake fixture defines the `VsCsharpSourceGroup` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, set, add_library, source_group, include, configure_file, target_sources, csharp_set_designer_cs_properties. Notable variables/properties: CMAKE_CONFIGURATION_TYPES, SRC_FILES, CMAKE_CURRENT_SOURCE_DIR, IMAGE_FILES, RESOURCE_FILES, SHARED, FILES, PRIVATE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: VsCsharpSourceGroup-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, set, add_library, source_group, include, configure_file, target_sources, csharp_set_designer_cs_properties Local companions: VsCsharpSourceGroup-check.cmake File snapshot: enable_language(CSharp) set(CMAKE_CONFIGURATION_TYPES Debug) set(SRC_FILES ${CMAKE_CURRENT_SOURCE_DIR}/CSharpSourceGroup/foo.cs ${CMAKE_CURRENT_SOURCE_DIR}/CSharpSourceGroup/nested/baz.cs ) set(IMAGE_FILES ${CMAKE_CURRENT_SOURCE_DIR}/CSharpSourceGroup/Images/e
