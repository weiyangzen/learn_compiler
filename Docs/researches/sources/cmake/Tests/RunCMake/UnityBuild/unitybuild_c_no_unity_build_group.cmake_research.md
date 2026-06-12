# Research: sources/cmake/Tests/RunCMake/UnityBuild/unitybuild_c_no_unity_build_group.cmake

## Purpose
This CMake fixture defines the `unitybuild_c_no_unity_build_group` scenario in `UnityBuild`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: project, set, foreach, file, list, endforeach, add_library, set_target_properties, set_source_files_properties. Notable variables/properties: RANGE, CMAKE_CURRENT_BINARY_DIR, WRITE, APPEND, SHARED, UNITY_BUILD, PROPERTIES, UNITY_BUILD_MODE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: unitybuild_c_no_unity_build_group-check.cmake

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: project, set, foreach, file, list, endforeach, add_library, set_target_properties Local companions: unitybuild_c_no_unity_build_group-check.cmake File snapshot: project(unitybuild_c_no_unity_build C) set(srcs "") foreach(s RANGE 1 8) set(src "${CMAKE_CURRENT_BINARY_DIR}/s${s}.c") file(WRITE "${src}" "int s${s}(void) { return 0; }\n") list(APPEND srcs "${src}") endforeach() add_library(tgt SHARED ${srcs}) #These should
