# Research: sources/cmake/Tests/RunCMake/VS10Project/VsSdkDirectories.cmake

## Purpose
This CMake fixture defines the `VsSdkDirectories` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, set, add_library. Notable variables/properties: CXX, CMAKE_VS_SDK_EXECUTABLE_DIRECTORIES, SDK, CMAKE_VS_SDK_INCLUDE_DIRECTORIES, CMAKE_VS_SDK_REFERENCE_DIRECTORIES, CMAKE_VS_SDK_LIBRARY_DIRECTORIES, CMAKE_VS_SDK_LIBRARY_WINRT_DIRECTORIES, CMAKE_VS_SDK_SOURCE_DIRECTORIES.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: foo.cpp, VsSdkDirectories-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, set, add_library Local companions: foo.cpp, VsSdkDirectories-check.cmake File snapshot: enable_language(CXX) set(CMAKE_VS_SDK_EXECUTABLE_DIRECTORIES "$(VC_ExecutablePath_x86);C:\\Program Files\\Custom-SDK\\;") set(CMAKE_VS_SDK_INCLUDE_DIRECTORIES "$(VC_IncludePath);C:\\Program Files\\Custom-SDK\\;") set(CMAKE_VS_SDK_REFERENCE_DIRECTORIES "$(VC_Re
