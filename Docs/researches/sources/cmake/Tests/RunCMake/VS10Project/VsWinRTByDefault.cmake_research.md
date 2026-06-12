# Research: sources/cmake/Tests/RunCMake/VS10Project/VsWinRTByDefault.cmake

## Purpose
This CMake fixture defines the `VsWinRTByDefault` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set, enable_language, add_library, target_compile_options. Notable variables/properties: CMAKE_VS_WINRT_BY_DEFAULT, CXX, PRIVATE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: empty.c, foo.cpp, VsWinRTByDefault-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set, enable_language, add_library, target_compile_options Local companions: empty.c, foo.cpp, VsWinRTByDefault-check.cmake File snapshot: set(CMAKE_VS_WINRT_BY_DEFAULT true) enable_language(C) enable_language(CXX) add_library(noFlagOnlyC empty.c) add_library(noFlagMixedCAndCXX empty.c foo.cpp) add_library(noFlagOnlyCXX foo.cpp) add_library(flagOnlyC empty.c) add_library(flagMixedCAndCXX empty.c 
