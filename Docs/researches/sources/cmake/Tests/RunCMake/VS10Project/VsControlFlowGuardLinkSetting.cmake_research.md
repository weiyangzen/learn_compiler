# Research: sources/cmake/Tests/RunCMake/VS10Project/VsControlFlowGuardLinkSetting.cmake

## Purpose
This CMake fixture defines the `VsControlFlowGuardLinkSetting` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, add_compile_options, string, add_library. Notable variables/properties: CXX, APPEND, CMAKE_SHARED_LINKER_FLAGS, SHARED.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: foo.cpp, VsControlFlowGuardLinkSetting-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, add_compile_options, string, add_library Local companions: foo.cpp, VsControlFlowGuardLinkSetting-check.cmake File snapshot: enable_language(CXX) # Add the Control Flow Guard compiler and linker option add_compile_options("/guard:cf") string(APPEND CMAKE_SHARED_LINKER_FLAGS " /guard:cf") add_library(ControlFlowGuardProject SHARED foo.cpp)
