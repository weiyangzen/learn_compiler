# Research: sources/cmake/Tests/RunCMake/VS10Project/VsPrecompileHeadersShort.cmake

## Purpose
This CMake fixture defines the `VsPrecompileHeadersShort` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set, project, add_library, target_precompile_headers. Notable variables/properties: CMAKE_INTERMEDIATE_DIR_STRATEGY, SHORT, CACHE, STRING, FORCE, CXX, SHARED, PRIVATE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: empty.cxx, VsPrecompileHeadersShort-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set, project, add_library, target_precompile_headers Local companions: empty.cxx, VsPrecompileHeadersShort-check.cmake File snapshot: set(CMAKE_INTERMEDIATE_DIR_STRATEGY SHORT CACHE STRING "" FORCE) project(VsPrecompileHeaders CXX) add_library(tgt SHARED empty.cxx) target_precompile_headers(tgt PRIVATE stdafx.h)
