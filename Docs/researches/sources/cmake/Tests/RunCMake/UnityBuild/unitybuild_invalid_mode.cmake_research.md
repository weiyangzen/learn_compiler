# Research: sources/cmake/Tests/RunCMake/UnityBuild/unitybuild_invalid_mode.cmake

## Purpose
This CMake fixture defines the `unitybuild_invalid_mode` scenario in `UnityBuild`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: project, set, foreach, file, list, endforeach, add_library, set_target_properties. Notable variables/properties: RANGE, CMAKE_CURRENT_BINARY_DIR, WRITE, APPEND, SHARED, PROPERTIES, UNITY_BUILD, UNITY_BUILD_MODE.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: unitybuild_invalid_mode-result.txt, unitybuild_invalid_mode-stderr.txt

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: project, set, foreach, file, list, endforeach, add_library, set_target_properties Local companions: unitybuild_invalid_mode-result.txt, unitybuild_invalid_mode-stderr.txt File snapshot: project(unitybuild_c C) set(srcs "") foreach(s RANGE 1 8) set(src "${CMAKE_CURRENT_BINARY_DIR}/s${s}.c") file(WRITE "${src}" "int s${s}(void) { return 0; }\n") list(APPEND srcs "${src}") endforeach() add_library(tgt SHARED ${srcs}) set_target_properties(tgt PR
