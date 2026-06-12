# Research: sources/cmake/Tests/RunCMake/VS10Project/DebugInformationFormat.cmake

## Purpose
This CMake fixture defines the `DebugInformationFormat` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set, cmake_policy, enable_language, add_library, set_property. Notable variables/properties: CMAKE_CONFIGURATION_TYPES, SET, CMP0141, NEW, CXX, CMAKE_MSVC_DEBUG_INFORMATION_FORMAT, TARGET, PROPERTY.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: empty.c, empty.cxx, DebugInformationFormat-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set, cmake_policy, enable_language, add_library, set_property Local companions: empty.c, empty.cxx, DebugInformationFormat-check.cmake File snapshot: set(CMAKE_CONFIGURATION_TYPES Debug Release MinSizeRel RelWithDebInfo) cmake_policy(SET CMP0141 NEW) enable_language(C) enable_language(CXX) add_library(default-C empty.c) add_library(default-CXX empty.cxx) set(CMAKE_MSVC_DEBUG_INFORMATION_FORMAT "") add_libra
