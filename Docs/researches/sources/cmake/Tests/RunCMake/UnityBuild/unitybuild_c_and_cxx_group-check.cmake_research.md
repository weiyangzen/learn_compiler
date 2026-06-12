# Research: sources/cmake/Tests/RunCMake/UnityBuild/unitybuild_c_and_cxx_group-check.cmake

## Purpose
This assertion script validates the `unitybuild_c_and_cxx_group-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: set, if, return, else, file, string, endif. Notable variables/properties: NOT, EXISTS, UNITY_BUILD_BATCH_SIZE, STRINGS, REGEX, MATCH.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: unitybuild_c_and_cxx_group.cmake

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: set, if, return, else, file, string, endif Local companions: unitybuild_c_and_cxx_group.cmake File snapshot: set(unitybuild_a_c "${RunCMake_TEST_BINARY_DIR}/CMakeFiles/tgt.dir/Unity/unity_a_c.c") if(NOT EXISTS "${unitybuild_a_c}") set(RunCMake_TEST_FAILED "Generated unity source files ${unitybuild_a_c} does not exist.") return() else() #verify that the 4 c file is pa
