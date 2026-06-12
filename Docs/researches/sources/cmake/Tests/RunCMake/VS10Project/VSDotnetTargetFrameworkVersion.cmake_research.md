# Research: sources/cmake/Tests/RunCMake/VS10Project/VSDotnetTargetFrameworkVersion.cmake

## Purpose
This CMake fixture defines the `VSDotnetTargetFrameworkVersion` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, if, return, endif, set, add_library. Notable variables/properties: NOT, CMAKE_DOTNET_TARGET_FRAMEWORK_VERSION, SHARED, CMAKE_DOTNET_TARGET_FRAMEWORK.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, if, return, endif, set, add_library File snapshot: enable_language(CSharp) if(NOT CMAKE_CSharp_COMPILER) return() endif() set(CMAKE_DOTNET_TARGET_FRAMEWORK_VERSION "v4.6.1") add_library(foo SHARED foo.cs) set(CMAKE_DOTNET_TARGET_FRAMEWORK "netcoreapp3.1") add_library(bar SHARED foo.cs)
