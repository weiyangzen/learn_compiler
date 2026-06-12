# Research: sources/cmake/Tests/RunCMake/VS10Project/CustomCommandParallelDisable-check.cmake

## Purpose
This assertion script validates the `CustomCommandParallelDisable-check.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: function, set, if, return, endif, file, foreach, elseif, endforeach, else, endfunction, check_build_in_parallel_setting. Notable variables/properties: NOT, EXISTS, PARENT_SCOPE, FALSE, STRINGS, LISTS, MATCHES, TRUE.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: CustomCommandParallelDisable-stderr.txt, CustomCommandParallelDisable.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: function, set, if, return, endif, file, foreach, elseif Local companions: CustomCommandParallelDisable-stderr.txt, CustomCommandParallelDisable.cmake File snapshot: # Check whether the 'BuildInParallel' setting is set as expected for a specified project file. # Note: if the setting is not present in the project file then it is assumed to be implicitly 'false'. function(check_build_in_parallel_setting projectFile expectedE
