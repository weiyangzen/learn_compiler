# Research: sources/cmake/Tests/RunCMake/VS10Project/VsImageVersion-check.cmake

## Purpose
This assertion script validates the `VsImageVersion-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: macro, if, set, return, endif, file, foreach, elseif, endforeach, endmacro, ensure_link_version. Notable variables/properties: NOT, EXISTS, STRINGS, LISTS, MATCHES, TRUE, STREQUAL, FALSE.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: VsImageVersion.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: macro, if, set, return, endif, file, foreach, elseif Local companions: VsImageVersion.cmake File snapshot: macro(ensure_link_version projectFile expected) if(NOT EXISTS "${projectFile}") set(RunCMake_TEST_FAILED "Project file ${projectFile} does not exist.") return() endif() file(STRINGS "${projectFile}" lines) set(version "") foreach(line IN LISTS lines) if(line M
