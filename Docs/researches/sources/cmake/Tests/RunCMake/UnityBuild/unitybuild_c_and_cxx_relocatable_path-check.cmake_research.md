# Research: sources/cmake/Tests/RunCMake/UnityBuild/unitybuild_c_and_cxx_relocatable_path-check.cmake

## Purpose
This assertion script validates the `unitybuild_c_and_cxx_relocatable_path-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: set, if, return, endif, string, file. Notable variables/properties: NOT, EXISTS, JOIN, EXPECTED_UNITY_FILE_CONTENT, STRINGS, MATCHES, EXPECTED_UNITY_FILE_CONTENT_CXX.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: unitybuild_c_and_cxx_relocatable_path.cmake

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: set, if, return, endif, string, file Local companions: unitybuild_c_and_cxx_relocatable_path.cmake File snapshot: set(unitybuild_c "${RunCMake_TEST_BINARY_DIR}/CMakeFiles/tgt.dir/Unity/unity_0_c.c") if(NOT EXISTS "${unitybuild_c}") set(RunCMake_TEST_FAILED "Generated unity source files ${unitybuild_c} does not exist.") return() endif() string(JOIN ".*" EXPECTED_UNITY_FILE
