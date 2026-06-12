# Research: sources/cmake/Tests/RunCMake/VisibilityPreset/PropertyTypo.cmake

## Purpose
This CMake fixture defines the `PropertyTypo` scenario in `VisibilityPreset`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, set, add_library, set_property. Notable variables/properties: CXX, CMAKE_CXX_COMPILE_OPTIONS_VISIBILITY_INLINES_HIDDEN, CMAKE_CXX_COMPILE_OPTIONS_VISIBILITY, SHARED, TARGET, PROPERTY, CXX_VISIBILITY_PRESET.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: lib.cpp, PropertyTypo-result.txt, PropertyTypo-stderr.txt Nearest harness: `sources/cmake/Tests/RunCMake/VisibilityPreset/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, set, add_library, set_property Local companions: lib.cpp, PropertyTypo-result.txt, PropertyTypo-stderr.txt File snapshot: enable_language(CXX) # Ensure CMake warns even if toolchain does not really have these flags. set(CMAKE_CXX_COMPILE_OPTIONS_VISIBILITY_INLINES_HIDDEN "-fvisibility-inlines-hidden") set(CMAKE_CXX_COMPILE_OPTIONS_VISIBILITY "-fvisibility=") add_library(visibilit
