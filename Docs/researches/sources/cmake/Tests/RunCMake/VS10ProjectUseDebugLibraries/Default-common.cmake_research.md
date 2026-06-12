# Research: sources/cmake/Tests/RunCMake/VS10ProjectUseDebugLibraries/Default-common.cmake

## Purpose
This CMake fixture defines the `Default-common` scenario in `VS10ProjectUseDebugLibraries`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set, enable_language, add_library, set_property, add_custom_target. Notable variables/properties: CMAKE_CONFIGURATION_TYPES, CXX, TARGET, PROPERTY, COMMON_LANGUAGE_RUNTIME, MSVC_RUNTIME_LIBRARY.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: empty.cxx Nearest harness: `sources/cmake/Tests/RunCMake/VS10ProjectUseDebugLibraries/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set, enable_language, add_library, set_property, add_custom_target Local companions: empty.cxx File snapshot: set(CMAKE_CONFIGURATION_TYPES Debug Release) enable_language(CXX) # Test several generator code paths covering different target types. add_library(default empty.cxx) add_library(defaultCLR empty.cxx) set_property(TARGET defaultCLR PROPERTY COMMON_LANGUAGE_RUNT
