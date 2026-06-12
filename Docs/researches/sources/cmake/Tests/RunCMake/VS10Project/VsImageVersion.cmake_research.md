# Research: sources/cmake/Tests/RunCMake/VS10Project/VsImageVersion.cmake

## Purpose
This CMake fixture defines the `VsImageVersion` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, add_executable, add_library, set_property. Notable variables/properties: CXX, SHARED, TARGET, PROPERTY, VERSION.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: empty.c, empty.cxx, VsImageVersion-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, add_executable, add_library, set_property Local companions: empty.c, empty.cxx, VsImageVersion-check.cmake File snapshot: enable_language(C CXX) add_executable(app-C empty.c) add_executable(app-CXX empty.cxx) add_library(lib-C SHARED empty.c) add_library(lib-CXX SHARED empty.cxx) set_property(TARGET app-C PROPERTY VERSION 0.1) set_property(TARGET app-CXX PROPERTY VERSION 1.0) set
