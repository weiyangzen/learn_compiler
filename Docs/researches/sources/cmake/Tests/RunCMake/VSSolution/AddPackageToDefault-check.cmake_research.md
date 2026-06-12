# Research: sources/cmake/Tests/RunCMake/VSSolution/AddPackageToDefault-check.cmake

## Purpose
This assertion script validates the `AddPackageToDefault-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: include. Notable variables/properties: CMAKE_CURRENT_LIST_DIR.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: AddPackageToDefault-check-sln.cmake, AddPackageToDefault-check-slnx.cmake, AddPackageToDefault.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VSSolution/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: include Local companions: AddPackageToDefault-check-sln.cmake, AddPackageToDefault-check-slnx.cmake, AddPackageToDefault.cmake File snapshot: include(${CMAKE_CURRENT_LIST_DIR}/AddPackageToDefault-check-${sln_ext}.cmake)
