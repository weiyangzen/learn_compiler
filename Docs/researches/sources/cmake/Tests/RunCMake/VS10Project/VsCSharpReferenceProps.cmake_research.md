# Research: sources/cmake/Tests/RunCMake/VS10Project/VsCSharpReferenceProps.cmake

## Purpose
This CMake fixture defines the `VsCSharpReferenceProps` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, add_library, set, target_link_libraries, set_target_properties. Notable variables/properties: PROPERTIES, VS_DOTNET_REFERENCES, VS_DOTNET_REFERENCEPROP_.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: VsCSharpReferenceProps-check.cmake, VsCSharpReferenceProps-stderr.txt Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, add_library, set, target_link_libraries, set_target_properties Local companions: VsCSharpReferenceProps-check.cmake, VsCSharpReferenceProps-stderr.txt File snapshot: enable_language(CSharp) add_library(foo foo.cs) add_library(foo2 foo.cs) set(test1Reference "System") set(test1Tag "Hello") set(test1Value "World") set(test2Reference "foo2") set(test2Tag "Hallo") set(test2Value "Welt") target_link_libraries(foo foo2) set_targ
