# Research: sources/cmake/Tests/RunCMake/VsDotnetSdk/VsDotnetSdkCustomCommandsSource.cmake

## Purpose
This CMake fixture defines the `VsDotnetSdkCustomCommandsSource` scenario in `VsDotnetSdk`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, if, return, endif, set, add_custom_command, add_library. Notable variables/properties: NOT, CMAKE_DOTNET_SDK, NET, OUTPUT, COMMAND, CMAKE_COMMAND, CMAKE_CURRENT_SOURCE_DIR, DEPENDS.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: VsDotnetSdkCustomCommandsSource-build-stdout.txt Nearest harness: `sources/cmake/Tests/RunCMake/VsDotnetSdk/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, if, return, endif, set, add_custom_command, add_library Local companions: VsDotnetSdkCustomCommandsSource-build-stdout.txt File snapshot: enable_language(CSharp) if(NOT CMAKE_CSharp_COMPILER) return() endif() set(CMAKE_DOTNET_SDK "Microsoft.NET.Sdk") add_custom_command( OUTPUT bar.cs COMMAND ${CMAKE_COMMAND} -E copy "${CMAKE_CURRENT_SOURCE_DIR}/lib1.cs" bar.cs DEPENDS "${CMAKE_CURRENT_SOURCE_DIR
