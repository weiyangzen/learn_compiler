# Research: sources/cmake/Tests/RunCMake/VS10Project/VsDpiAwareBadParam.cmake

## Purpose
This CMake fixture defines the `VsDpiAwareBadParam` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set, enable_language, add_executable, set_property. Notable variables/properties: CMAKE_CONFIGURATION_TYPES, CXX, DPIAWARE, TGT, BADPARAM, TARGET, PROPERTY, VS_DPI_AWARE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: empty.c, empty.cxx, VsDpiAwareBadParam-result.txt, VsDpiAwareBadParam-stderr.txt Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set, enable_language, add_executable, set_property Local companions: empty.c, empty.cxx, VsDpiAwareBadParam-result.txt, VsDpiAwareBadParam-stderr.txt File snapshot: set(CMAKE_CONFIGURATION_TYPES Debug) enable_language(C) enable_language(CXX) add_executable(DPIAWARE-TGT-BADPARAM-C empty.c) set_property(TARGET DPIAWARE-TGT-BADPARAM-C PROPERTY VS_DPI_AWARE "Foo") add_executable(DPIAWARE-TGT-BADPARAM-CXX empty.cxx) set_proper
