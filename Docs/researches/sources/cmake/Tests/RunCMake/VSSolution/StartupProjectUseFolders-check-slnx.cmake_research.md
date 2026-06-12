# Research: sources/cmake/Tests/RunCMake/VSSolution/StartupProjectUseFolders-check-slnx.cmake

## Purpose
This assertion script validates the `StartupProjectUseFolders-check-slnx.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: RunCMake_check_slnx. Notable variables/properties: UTF, ZERO_CHECK, ALL_BUILD.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: StartupProjectUseFolders-check-sln.cmake, StartupProjectUseFolders-check.cmake, StartupProjectUseFolders.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VSSolution/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: RunCMake_check_slnx Local companions: StartupProjectUseFolders-check-sln.cmake, StartupProjectUseFolders-check.cmake, StartupProjectUseFolders.cmake File snapshot: RunCMake_check_slnx("${RunCMake_TEST_BINARY_DIR}/StartupProjectUseFolders.slnx" [[ ^<\?xml version="1\.0" encoding="UTF-8"\?> <Solution> <Configurations> <BuildType Name="Debug"/> <BuildType Name="Release"/> <BuildType Name="MinSizeRel"/> <BuildType Name="RelW
