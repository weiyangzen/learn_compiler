# Research: sources/cmake/Tests/RunCMake/VSSolution/AddPackageToDefault.cmake

## Purpose
This CMake fixture defines the `AddPackageToDefault` scenario in `VSSolution`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: include, set. Notable variables/properties: CMAKE_VS_INCLUDE_PACKAGE_TO_DEFAULT_BUILD, TRUE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: AddPackageToDefault-check-sln.cmake, AddPackageToDefault-check-slnx.cmake, AddPackageToDefault-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VSSolution/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: include, set Local companions: AddPackageToDefault-check-sln.cmake, AddPackageToDefault-check-slnx.cmake, AddPackageToDefault-check.cmake File snapshot: include(CPack) set(CMAKE_VS_INCLUDE_PACKAGE_TO_DEFAULT_BUILD TRUE)
