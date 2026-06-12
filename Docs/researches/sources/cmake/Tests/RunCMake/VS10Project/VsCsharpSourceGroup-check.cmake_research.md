# Research: sources/cmake/Tests/RunCMake/VS10Project/VsCsharpSourceGroup-check.cmake

## Purpose
This assertion script validates the `VsCsharpSourceGroup-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: set, if, return, endif, file, include, foreach, find_source_group, endforeach. Notable variables/properties: NOT, EXISTS, STRINGS, SOURCE_GROUPS_TO_FIND, GROUP_NAME, LISTS, SOURCE_GROUP_FOUND.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: VsCsharpSourceGroupHelpers.cmake, VsCsharpSourceGroup.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: set, if, return, endif, file, include, foreach, find_source_group Local companions: VsCsharpSourceGroupHelpers.cmake, VsCsharpSourceGroup.cmake File snapshot: set(csProjFile "${RunCMake_TEST_BINARY_DIR}/VsCsharpSourceGroup.csproj") if(NOT EXISTS "${csProjFile}") set(RunCMake_TEST_FAILED "Project file ${csProjFile} does not exist.") return() endif() file(STRINGS "${csProjFile}" lines) include(${RunCMake_TEST_SOURCE_D
