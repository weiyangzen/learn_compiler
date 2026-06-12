# Research: sources/cmake/Tests/RunCMake/VS10Project/SourceGroupHelpers.cmake

## Purpose
This CMake fixture defines the `SourceGroupHelpers` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: function, set, string, foreach, if, return, endif, endforeach, endfunction. Notable variables/properties: LINES, NAME, REPLACE, LISTS, MATCHES, PARENT_SCOPE, FILTER_FOUND, NOT.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: function, set, string, foreach, if, return, endif, endforeach File snapshot: function(find_source_group LINES NAME) set(foundFileFilter 0) set(foundFilter 0) string(REPLACE "\\" "\\\\" regexName "${NAME}") foreach(line IN LISTS LINES) if(line MATCHES "<Filter>${regexName}</Filter>") if(foundFileFilter) set(RunCMake_TEST_FAILED "Multipl
