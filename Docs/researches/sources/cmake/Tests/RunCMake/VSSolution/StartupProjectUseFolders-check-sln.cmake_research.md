# Research: sources/cmake/Tests/RunCMake/VSSolution/StartupProjectUseFolders-check-sln.cmake

## Purpose
This assertion script validates the `StartupProjectUseFolders-check-sln.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: getProjectNames, list, if, error, endif. Notable variables/properties: GET, NOT, STREQUAL.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: StartupProjectUseFolders-check-slnx.cmake, StartupProjectUseFolders-check.cmake, StartupProjectUseFolders.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VSSolution/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: getProjectNames, list, if, error, endif Local companions: StartupProjectUseFolders-check-slnx.cmake, StartupProjectUseFolders-check.cmake, StartupProjectUseFolders.cmake File snapshot: getProjectNames(projects) list(GET projects 0 first_project) if(NOT first_project STREQUAL "CMakePredefinedTargets") error("CMakePredefinedTargets is not the first project") endif() list(GET projects 1 second_project) if(NOT second_project STREQUAL "TestStartu
