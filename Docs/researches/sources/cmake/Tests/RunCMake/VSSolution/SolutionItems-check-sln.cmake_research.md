# Research: sources/cmake/Tests/RunCMake/VSSolution/SolutionItems-check-sln.cmake

## Purpose
This assertion script validates the `SolutionItems-check-sln.cmake` outcome by examining generated files, project metadata, or diagnostic state after the paired RunCMake scenario has executed.

## Important APIs/Data Structures
Primary CMake commands: function, list, set, endfunction, if, unset, else, endif, macro, endmacro, return, file. Notable variables/properties: APPEND, PARENT_SCOPE, LENGTH, FIND, LESS, GET, NOT, EXISTS.

## Control Flow
Control flow is defensive and top-to-bottom: it computes artifact paths, checks for existence or regex/content matches, and sets `RunCMake_TEST_FAILED` before returning on the first mismatch.

## Dependencies
Companion files: solution-item-0-1.txt, solution-item-1-1.txt, solution-item-2-1.txt, solution-item-2-2.txt, SolutionItems-check-slnx.cmake, SolutionItems-check.cmake, SolutionItems.cmake Nearest harness: `sources/cmake/Tests/RunCMake/VSSolution/RunCMakeTest.cmake`

## Integration Points
It plugs into the local RunCMake driver as a post-configure or post-build oracle and is coupled to the case family through sibling `*.cmake`, `*-stdout.txt`, `*-stderr.txt`, or `*-result.txt` artifacts.

## Risks
These checks are sensitive to generator naming, path layout, XML/project formatting, and exact emitted file content; minor upstream changes can fail the test even when the high-level feature still works.

## Test/Build Signals
Commands seen: function, list, set, endfunction, if, unset, else, endif Local companions: solution-item-0-1.txt, solution-item-1-1.txt, solution-item-2-1.txt, solution-item-2-2.txt, SolutionItems-check-slnx.cmake, SolutionItems-check.cmake, SolutionItems.cmake File snapshot: function(MapAppend map key value) list(APPEND "${map}_k" "${key}") list(APPEND "${map}_v" "${value}") set("${map}_k" "${${map}_k}" PARENT_SCOPE) set("${map}_v" "${${map}_v}" PARENT_SCOPE) endfunction() function(MapLength map out_variable) list(LENGTH "${map}_k
