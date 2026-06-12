# Research: sources/cmake/Tests/RunCMake/UnityBuild/unitybuild_anon_ns_group_mode.cmake

## Purpose
This CMake fixture defines the `unitybuild_anon_ns_group_mode` scenario in `UnityBuild`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: project, include, write_unity_build_anon_ns_test_files, add_library, set_target_properties, set_source_files_properties. Notable variables/properties: CXX, CMAKE_CURRENT_SOURCE_DIR, SHARED, PROPERTIES, UNITY_BUILD, UNITY_BUILD_MODE, GROUP, UNITY_BUILD_UNIQUE_ID.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Referenced local files: unitybuild_anon_ns_test_files.cmake

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: project, include, write_unity_build_anon_ns_test_files, add_library, set_target_properties, set_source_files_properties Local companions: unitybuild_anon_ns_test_files.cmake File snapshot: project(unitybuild_anon_ns_group_mode CXX) include(${CMAKE_CURRENT_SOURCE_DIR}/unitybuild_anon_ns_test_files.cmake) write_unity_build_anon_ns_test_files(srcs) add_library(tgt SHARED ${srcs}) set_target_properties(tgt PROPERTIES UNITY_BUILD ON UNITY_BUILD_MODE 
