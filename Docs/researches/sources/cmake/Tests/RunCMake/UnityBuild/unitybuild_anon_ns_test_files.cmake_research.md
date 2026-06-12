# Research: sources/cmake/Tests/RunCMake/UnityBuild/unitybuild_anon_ns_test_files.cmake

## Purpose
This CMake fixture defines the `unitybuild_anon_ns_test_files` scenario in `UnityBuild`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: function, set, foreach, file, list, endforeach, endfunction. Notable variables/properties: OUTVAR, RANGE, CMAKE_CURRENT_BINARY_DIR, WRITE, CONFIG_H, MY_ANON_NAMESPACE, MY_ANON_ID, MY_ANON.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Dependencies are local to the containing test directory plus the standard CMake/RunCMake environment.

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: function, set, foreach, file, list, endforeach, endfunction File snapshot: function(write_unity_build_anon_ns_test_files OUTVAR) set(srcs) foreach(s RANGE 1 8) set(src "${CMAKE_CURRENT_BINARY_DIR}/s${s}.cpp") file(WRITE "${src}" " #ifndef CONFIG_H #define CONFIG_H #define MY_ANON_NAMESPACE MY_ANON_ID #define MY_ANON(Name) MY_ANON_NAM
