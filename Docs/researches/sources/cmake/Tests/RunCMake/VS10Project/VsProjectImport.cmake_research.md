# Research: sources/cmake/Tests/RunCMake/VS10Project/VsProjectImport.cmake

## Purpose
This CMake fixture defines the `VsProjectImport` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, add_library, set, set_property. Notable variables/properties: CXX, TARGET, PROPERTY, VS_PROJECT_IMPORT.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: foo.cpp, VsProjectImport-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, add_library, set, set_property Local companions: foo.cpp, VsProjectImport-check.cmake File snapshot: enable_language(CXX) add_library(foo foo.cpp) set(test1Import "path/to/nuget_packages/Foo.1.0.0/build/Foo.props") set(test2Import "path/to/nuget_packages/Bar.1.0.0/build/Bar.props") set_property(TARGET foo PROPERTY VS_PROJECT_IMPORT ${test1Import} ${test2Impor
