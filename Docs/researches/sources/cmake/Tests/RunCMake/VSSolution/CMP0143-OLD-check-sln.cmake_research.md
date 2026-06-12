# Research: sources/cmake/Tests/RunCMake/VSSolution/CMP0143-OLD-check-sln.cmake

## Purpose
This assertion script validates the `CMP0143-OLD-check-sln.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: getProjectNames, list, if, error, endif. Notable variables/properties: FIND, NOT, EQUAL, CMP0143, OLD.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: CMP0143-OLD-check-slnx.cmake, CMP0143-OLD-check.cmake, CMP0143-OLD-stderr.txt, CMP0143-OLD.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VSSolution/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: getProjectNames, list, if, error, endif Local companions: CMP0143-OLD-check-slnx.cmake, CMP0143-OLD-check.cmake, CMP0143-OLD-stderr.txt, CMP0143-OLD.cmake File snapshot: getProjectNames(projects) list(FIND projects "CMakePredefinedTargets" found) if(NOT (found EQUAL "-1")) error("CMakePredefinedTargets should not be defined when CMP0143 is OLD!") endif()
