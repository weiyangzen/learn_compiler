# Research: sources/cmake/Tests/RunCMake/UseSWIG/CMP0078-common.cmake

## Purpose
This CMake fixture defines the `CMP0078-common` scenario in `UseSWIG`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: cmake_policy, set, include, swig_add_library, get_property, message. Notable variables/properties: SET, CMP0086, NEW, SWIG_EXECUTABLE, SWIG_DIR, LANGUAGE, TYPE, MODULE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Nearest harness: `sources/cmake/Tests/RunCMake/UseSWIG/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: cmake_policy, set, include, swig_add_library, get_property, message File snapshot: cmake_policy(SET CMP0086 NEW) set(SWIG_EXECUTABLE "swig") set(SWIG_DIR "/swig") include(UseSWIG) swig_add_library(example LANGUAGE python TYPE MODULE SOURCES example.i) get_property(prefix TARGET ${SWIG_MODULE_example_REAL_NAME} PROPERTY PREFIX) message(STATUS
