# Research: sources/cmake/Tests/RunCMake/UseSWIG/SetPOSTFIX.cmake

## Purpose
This CMake fixture defines the `SetPOSTFIX` scenario in `UseSWIG`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: enable_language, include, cmake_policy, find_package, swig_add_library, target_link_libraries, if, set, else, endif, add_test. Notable variables/properties: SET, CMP0078, NEW, CMP0086, DEBUG_POSTFIX, REQUIRED, COMPONENTS, SWIG.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: runme.py Nearest harness: `sources/cmake/Tests/RunCMake/UseSWIG/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: enable_language, include, cmake_policy, find_package, swig_add_library, target_link_libraries, if, set Local companions: runme.py File snapshot: enable_language(C) include(CTest) cmake_policy(SET CMP0078 NEW) cmake_policy(SET CMP0086 NEW) # Development.Module should be enough to get DEBUG_POSTFIX. find_package(Python REQUIRED COMPONENTS Development.Module) find_package(SWIG) include(UseSWIG) swig_add_l
