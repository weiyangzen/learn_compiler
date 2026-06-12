# Research: sources/cmake/Tests/RunCMake/UnityBuild/unitybuild_relocatable_locations.cmake

## Purpose
This CMake fixture defines the `unitybuild_relocatable_locations` scenario in `UnityBuild`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set, project, foreach, file, list, endforeach, add_library, set_target_properties. Notable variables/properties: CMAKE_INTERMEDIATE_DIR_STRATEGY, FULL, CACHE, STRING, FORCE, RANGE, CMAKE_CURRENT_BINARY_DIR, WRITE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: unitybuild_relocatable_locations-check.cmake

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set, project, foreach, file, list, endforeach, add_library, set_target_properties Local companions: unitybuild_relocatable_locations-check.cmake File snapshot: set(CMAKE_INTERMEDIATE_DIR_STRATEGY FULL CACHE STRING "" FORCE) project(unitybuild_relocatable_locations C) # Binary path relative source file set(srcs "") foreach(s RANGE 1 3) set(src "${CMAKE_CURRENT_BINARY_DIR}/s${s}.c") file(WRITE "${src}" "int s${s}(void)
