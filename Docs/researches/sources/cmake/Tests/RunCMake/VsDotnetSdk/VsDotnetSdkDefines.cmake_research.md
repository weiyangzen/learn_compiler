# Research: sources/cmake/Tests/RunCMake/VsDotnetSdk/VsDotnetSdkDefines.cmake

## Purpose
This CMake fixture defines the `VsDotnetSdkDefines` scenario in `VsDotnetSdk`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, if, return, endif, set, add_executable, target_compile_definitions. Notable variables/properties: NOT, CMAKE_DOTNET_SDK, NET, CMAKE_DOTNET_TARGET_FRAMEWORK_VERSION, PUBLIC, MY_FOO_DEFINE, MY_BAR_ASSIGNMENT, CONFIG.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: VsDotnetSdkDefines-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VsDotnetSdk/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, if, return, endif, set, add_executable, target_compile_definitions Local companions: VsDotnetSdkDefines-check.cmake File snapshot: enable_language(CSharp) if(NOT CMAKE_CSharp_COMPILER) return() endif() set(CMAKE_DOTNET_SDK "Microsoft.NET.Sdk") set(CMAKE_DOTNET_TARGET_FRAMEWORK_VERSION "net5.0") add_executable(foo csharponly.cs lib1.cs) # Issue 23376 target_compile_definitions( foo PUBLIC 
