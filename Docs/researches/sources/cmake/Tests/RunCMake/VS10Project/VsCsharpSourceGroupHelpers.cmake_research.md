# Research: sources/cmake/Tests/RunCMake/VS10Project/VsCsharpSourceGroupHelpers.cmake

## Purpose
This CMake fixture defines the `VsCsharpSourceGroupHelpers` scenario in `VS10Project`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: function, set, foreach, if, endif, endforeach, return, endfunction. Notable variables/properties: LINES, NAME, LISTS, MATCHES, NOT, PARENT_SCOPE, SOURCE_GROUP_FOUND.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Nearest harness: `sources/cmake/Tests/RunCMake/VS10Project/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: function, set, foreach, if, endif, endforeach, return, endfunction File snapshot: function(find_source_group LINES NAME) set(foundSourceGroupLink 0) foreach(line IN LISTS LINES) if(line MATCHES "<Link>${NAME}</Link>") set(foundSourceGroupLink 1) endif() endforeach() if(NOT foundSourceGroupLink) set(RunCMake_TEST_FAILED "Source group link fo
