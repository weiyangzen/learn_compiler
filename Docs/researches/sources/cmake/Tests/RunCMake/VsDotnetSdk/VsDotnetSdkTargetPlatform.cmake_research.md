# Research: sources/cmake/Tests/RunCMake/VsDotnetSdk/VsDotnetSdkTargetPlatform.cmake

## Purpose
This CMake fixture defines the `VsDotnetSdkTargetPlatform` scenario in `VsDotnetSdk`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, set, add_executable, set_target_properties. Notable variables/properties: CMAKE_DOTNET_SDK, NET, PROPERTIES, CMAKE_VS_PLATFORM_NAME.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: VsDotnetSdkTargetPlatform-check-sln.cmake, VsDotnetSdkTargetPlatform-check-slnx.cmake, VsDotnetSdkTargetPlatform-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VsDotnetSdk/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, set, add_executable, set_target_properties Local companions: VsDotnetSdkTargetPlatform-check-sln.cmake, VsDotnetSdkTargetPlatform-check-slnx.cmake, VsDotnetSdkTargetPlatform-check.cmake File snapshot: enable_language(CSharp) set(CMAKE_DOTNET_SDK "Microsoft.NET.Sdk") add_executable(foo csharponly.cs lib1.cs) set_target_properties(foo PROPERTIES VS_GLOBAL_Platforms "${CMAKE_VS_PLATFORM_NAME}" VS_GLOBAL_PlatformTarget "${CMAKE_VS_PLATFORM_NAME}" )
