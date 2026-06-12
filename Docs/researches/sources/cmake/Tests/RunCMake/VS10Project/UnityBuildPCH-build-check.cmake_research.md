# Research: sources/cmake/Tests/RunCMake/VS10Project/UnityBuildPCH-build-check.cmake

## Purpose
This assertion script validates the `UnityBuildPCH-build-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: set, if, return, endif. Notable variables/properties: NOT, EXISTS.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: UnityBuildPCH.c, UnityBuildPCH.cmake, UnityBuildPCH.h Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: set, if, return, endif Local companions: UnityBuildPCH.c, UnityBuildPCH.cmake, UnityBuildPCH.h File snapshot: set(obj "${RunCMake_TEST_BINARY_DIR}/UnityBuildPCH.dir/Debug/UnityBuildPCH.obj") if(NOT EXISTS "${obj}") set(RunCMake_TEST_FAILED "Expected object file does not exist:\n ${obj}") return() endif() set(lib "${RunCMake_TEST_BINARY_DIR}/Debug/UnityBuildPCH.lib") i
