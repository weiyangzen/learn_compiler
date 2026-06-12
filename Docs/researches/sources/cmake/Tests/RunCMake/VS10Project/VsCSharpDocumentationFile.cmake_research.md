# Research: sources/cmake/Tests/RunCMake/VS10Project/VsCSharpDocumentationFile.cmake

## Purpose
This CMake fixture defines the `VsCSharpDocumentationFile` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set, enable_language, add_library, set_target_properties. Notable variables/properties: CMAKE_CONFIGURATION_TYPES, SHARED, PROPERTIES, VS_DOTNET_DOCUMENTATION_FILE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: VsCSharpDocumentationFile-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set, enable_language, add_library, set_target_properties Local companions: VsCSharpDocumentationFile-check.cmake File snapshot: set(CMAKE_CONFIGURATION_TYPES Debug) enable_language(CSharp) add_library(foo SHARED foo.cs) set_target_properties(foo PROPERTIES VS_DOTNET_DOCUMENTATION_FILE foo.xml)
