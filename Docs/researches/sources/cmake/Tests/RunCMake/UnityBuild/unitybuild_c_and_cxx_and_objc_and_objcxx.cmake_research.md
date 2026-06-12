# Research: sources/cmake/Tests/RunCMake/UnityBuild/unitybuild_c_and_cxx_and_objc_and_objcxx.cmake

## Purpose
This CMake fixture defines the `unitybuild_c_and_cxx_and_objc_and_objcxx` scenario in `UnityBuild`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: project, set, foreach, file, list, endforeach, add_library, set_target_properties. Notable variables/properties: CXX, OBJC, OBJCXX, RANGE, CMAKE_CURRENT_BINARY_DIR, WRITE, APPEND, SHARED.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Dependencies are local to the containing test directory plus the standard CMake/RunCMake environment.

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: project, set, foreach, file, list, endforeach, add_library, set_target_properties File snapshot: project(unitybuild_c_and_cxx_and_objc_and_objcxx C CXX OBJC OBJCXX) set(srcs "") foreach(s RANGE 1 8) set(src_c "${CMAKE_CURRENT_BINARY_DIR}/s${s}.c") file(WRITE "${src_c}" "int s${s}(void) { return 0; }\n") set(src_cxx "${CMAKE_CURRENT_BINARY_DIR}/s${s}.cxx")
