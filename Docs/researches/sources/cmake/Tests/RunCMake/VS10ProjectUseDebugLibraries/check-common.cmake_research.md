# Research: sources/cmake/Tests/RunCMake/VS10ProjectUseDebugLibraries/check-common.cmake

## Purpose
This assertion script validates the `check-common.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: cmake_policy, function, set, if, return, endif, file, foreach, string, elseif, else, unset. Notable variables/properties: SET, CMP0140, NEW, NOT, EXISTS, STRINGS, LISTS, MATCHES.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Nearest harness: `sources/cmake/Tests/RunCMake/VS10ProjectUseDebugLibraries/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: cmake_policy, function, set, if, return, endif, file, foreach File snapshot: cmake_policy(SET CMP0140 NEW) function(UseDebugLibraries_check tgt udl_expect_debug udl_expect_release) set(vcProjectFile "${RunCMake_TEST_BINARY_DIR}/${tgt}.vcxproj") if(NOT EXISTS "${vcProjectFile}") set(RunCMake_TEST_FAILED "Project file ${tgt}.vcxproj does
