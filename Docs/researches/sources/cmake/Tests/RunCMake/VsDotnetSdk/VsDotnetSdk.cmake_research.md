# Research: sources/cmake/Tests/RunCMake/VsDotnetSdk/VsDotnetSdk.cmake

## Purpose
This CMake fixture defines the `VsDotnetSdk` scenario in `VsDotnetSdk`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, set, if, else, endif, add_library, set_target_properties, add_executable, target_link_libraries. Notable variables/properties: CMAKE_DOTNET_TARGET_FRAMEWORK, CMAKE_DOTNET_SDK, NET, CMAKE_VS_PLATFORM_NAME, STREQUAL, ARM64, VS_RT_IDENTIFIER, SHARED.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Nearest harness: `sources/cmake/Tests/RunCMake/VsDotnetSdk/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, set, if, else, endif, add_library, set_target_properties, add_executable File snapshot: # a simple CSharp only test case enable_language(CSharp) set(CMAKE_DOTNET_TARGET_FRAMEWORK net472) set(CMAKE_DOTNET_SDK "Microsoft.NET.Sdk") if(CMAKE_VS_PLATFORM_NAME STREQUAL "ARM64") set(VS_RT_IDENTIFIER arm64) else() set(VS_RT_IDENTIFIER win10-x64) endif() 
