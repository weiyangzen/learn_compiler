# Research: sources/cmake/Tests/RunCMake/UseSWIG/CMP0086-common.cmake

## Purpose
This CMake fixture defines the `CMP0086-common` scenario in `UseSWIG`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: cmake_policy, find_package, include, set_property, swig_add_library, target_link_libraries. Notable variables/properties: SET, CMP0078, NEW, REQUIRED, COMPONENTS, SWIG, SOURCE, PROPERTY.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Nearest harness: `sources/cmake/Tests/RunCMake/UseSWIG/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: cmake_policy, find_package, include, set_property, swig_add_library, target_link_libraries File snapshot: cmake_policy(SET CMP0078 NEW) find_package(Python REQUIRED COMPONENTS Development) find_package (SWIG REQUIRED) include(UseSWIG) set_property (SOURCE example.i PROPERTY SWIG_MODULE_NAME "new_example") swig_add_library(example LANGUAGE python TYPE MODULE SOURCE
