# Research: sources/cmake/Tests/RunCMake/VsDotnetSdk/VsDotnetSdkConfigurations.cmake

## Purpose
This CMake fixture defines the `VsDotnetSdkConfigurations` scenario in `VsDotnetSdk`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, if, return, endif, set, list, add_library. Notable variables/properties: NOT, CMAKE_SHARED_LINKER_FLAGS_EXTRATESTCONFIG, APPEND, CMAKE_CONFIGURATION_TYPES, CMAKE_DOTNET_SDK, NET, SHARED.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: VsDotnetSdkConfigurations-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VsDotnetSdk/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, if, return, endif, set, list, add_library Local companions: VsDotnetSdkConfigurations-check.cmake File snapshot: enable_language(CSharp) if(NOT CMAKE_CSharp_COMPILER) return() endif() set(CMAKE_SHARED_LINKER_FLAGS_EXTRATESTCONFIG "${CMAKE_SHARED_LINKER_FLAGS_Debug}") list(APPEND CMAKE_CONFIGURATION_TYPES ExtraTestConfig) set(CMAKE_DOTNET_SDK "Microsoft.NET.Sdk") add_libr
