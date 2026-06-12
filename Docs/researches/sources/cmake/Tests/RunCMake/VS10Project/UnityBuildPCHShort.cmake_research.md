# Research: sources/cmake/Tests/RunCMake/VS10Project/UnityBuildPCHShort.cmake

## Purpose
This CMake fixture defines the `UnityBuildPCHShort` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set, enable_language, add_library, target_precompile_headers, set_property. Notable variables/properties: CMAKE_INTERMEDIATE_DIR_STRATEGY, SHORT, CACHE, STRING, FORCE, STATIC, PRIVATE, TARGET.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: UnityBuildPCH.c, UnityBuildPCH.h, UnityBuildPCHShort-build-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set, enable_language, add_library, target_precompile_headers, set_property Local companions: UnityBuildPCH.c, UnityBuildPCH.h, UnityBuildPCHShort-build-check.cmake File snapshot: set(CMAKE_INTERMEDIATE_DIR_STRATEGY SHORT CACHE STRING "" FORCE) enable_language(C) add_library(UnityBuildPCH STATIC UnityBuildPCH.c) target_precompile_headers(UnityBuildPCH PRIVATE UnityBuildPCH.h) set_property(TARGET UnityBuildPCH PROPERTY UNITY_BUILD ON)
