# Research: sources/cmake/Tests/RunCMake/UnityBuild/unitybuild_anon_ns-build-check.cmake

## Purpose
This assertion script validates the `unitybuild_anon_ns-build-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: set, file, foreach, if, return, endif, endforeach. Notable variables/properties: STRINGS, ITEMS, NOT, MATCHES.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: unitybuild_anon_ns.cmake

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: set, file, foreach, if, return, endif, endforeach Local companions: unitybuild_anon_ns.cmake File snapshot: set(unitybuild_0 "${RunCMake_TEST_BINARY_DIR}/CMakeFiles/tgt.dir/Unity/unity_0_cxx.cxx") file(STRINGS ${unitybuild_0} src) foreach(expectedRegex IN ITEMS "SRC_f\\.cxx" "BLD_s1\\.cpp") if(NOT "${src}" MATCHES "${expectedRegex}") set(RunCMake_TEST_FAILED "Genera
