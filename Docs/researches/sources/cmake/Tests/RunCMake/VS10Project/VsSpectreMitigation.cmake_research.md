# Research: sources/cmake/Tests/RunCMake/VS10Project/VsSpectreMitigation.cmake

## Purpose
This CMake fixture defines the `VsSpectreMitigation` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set, enable_language, add_library, target_compile_options. Notable variables/properties: CMAKE_CONFIGURATION_TYPES, PRIVATE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: empty.c, VsSpectreMitigation-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set, enable_language, add_library, target_compile_options Local companions: empty.c, VsSpectreMitigation-check.cmake File snapshot: set(CMAKE_CONFIGURATION_TYPES Debug) enable_language(C) add_library(SpectreMitigationOn-C empty.c) target_compile_options(SpectreMitigationOn-C PRIVATE -Qspectre) add_library(SpectreMitigationOff-C empty.c) target_compile_options(SpectreMitigationOff-C PRIVATE
