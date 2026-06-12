# Research: sources/cmake/Tests/RunCMake/VS10Project/UnityBuildNativeGroupedShort.cmake

## Purpose
This CMake fixture defines the `UnityBuildNativeGroupedShort` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: set, project, foreach, file, list, endforeach, add_library, set_target_properties, set_source_files_properties. Notable variables/properties: CMAKE_INTERMEDIATE_DIR_STRATEGY, SHORT, CACHE, STRING, FORCE, RANGE, CMAKE_CURRENT_BINARY_DIR, WRITE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: UnityBuildNativeGroupedShort-check.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: set, project, foreach, file, list, endforeach, add_library, set_target_properties Local companions: UnityBuildNativeGroupedShort-check.cmake File snapshot: set(CMAKE_INTERMEDIATE_DIR_STRATEGY SHORT CACHE STRING "" FORCE) project(unitybuild_c C) set(srcs "") foreach(s RANGE 1 8) set(src "${CMAKE_CURRENT_BINARY_DIR}/s${s}.c") file(WRITE "${src}" "int s${s}(void) { return 0; }\n") list(APPEND srcs "${src}") endforea
