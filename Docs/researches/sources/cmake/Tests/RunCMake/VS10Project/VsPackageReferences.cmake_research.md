# Research: sources/cmake/Tests/RunCMake/VS10Project/VsPackageReferences.cmake

## Purpose
This CMake fixture defines the `VsPackageReferences` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, set, add_library, set_property, install. Notable variables/properties: CXX, CMAKE_DOTNET_TARGET_FRAMEWORK_VERSION, TARGET, PROPERTY, VS_PACKAGE_REFERENCES, SFML_2, INSTALL_CMAKE_DIR, TARGETS.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: foo.cpp, VsPackageReferences-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, set, add_library, set_property, install Local companions: foo.cpp, VsPackageReferences-check.cmake File snapshot: enable_language(CXX) set(CMAKE_DOTNET_TARGET_FRAMEWORK_VERSION "v4.7.2") add_library(foo foo.cpp) set_property(TARGET foo PROPERTY VS_PACKAGE_REFERENCES "boost_1.7.0;SFML_2.2.0") # install and export the targets to test the correct behavior # nuget restore wil
