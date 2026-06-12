# Research: sources/cmake/Tests/RunCMake/VsDotnetSdk/DotnetSdkVariables.cmake

## Purpose
This CMake fixture defines the `DotnetSdkVariables` scenario in `VsDotnetSdk`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, if, return, endif, set, add_library. Notable variables/properties: NOT, CMAKE_DOTNET_SDK, NET, SHARED.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: DotnetSdkVariables-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VsDotnetSdk/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, if, return, endif, set, add_library Local companions: DotnetSdkVariables-check.cmake File snapshot: enable_language(CSharp) if(NOT CMAKE_CSharp_COMPILER) return() endif() set(CMAKE_DOTNET_SDK "Microsoft.NET.Sdk") add_library(foo SHARED lib1.cs) set(CMAKE_DOTNET_SDK "Microsoft.NET.Sdk.Web") add_library(bar SHARED lib1.cs) set(CMAKE_DOTNET_SDK "") add_library(
