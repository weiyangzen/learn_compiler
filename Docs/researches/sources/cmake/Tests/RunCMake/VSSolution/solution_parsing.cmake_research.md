# Research: sources/cmake/Tests/RunCMake/VSSolution/solution_parsing.cmake

## Purpose
This CMake fixture defines the `solution_parsing` scenario in `VSSolution`, configuring a focused generator, policy, property, or language-interaction test from top-level declarations.

## Important APIs/Data Structures
Primary CMake commands: macro, set, return, endmacro, if, error, endif, file, foreach, elseif, list, endforeach. Notable variables/properties: NOT, EXISTS, STRINGS, FALSE, LISTS, MATCHES, TRUE, APPEND.

## Control Flow
Execution is declarative and mostly top-to-bottom: the script enables languages when needed, creates targets or helper files, and then applies the property, policy, or generator behavior under test.

## Dependencies
Nearest harness: `sources/cmake/Tests/RunCMake/VSSolution/RunCMakeTest.cmake`

## Integration Points
It integrates with sibling check and golden-output files in the same case family and is typically invoked indirectly by the local `RunCMakeTest.cmake` driver or directory `CMakeLists.txt`.

## Risks
Because the fixture is small and property-driven, subtle policy defaults, generator differences, or language/tool availability changes can alter behavior without much local code changing.

## Test/Build Signals
Commands seen: macro, set, return, endmacro, if, error, endif, file File snapshot: macro(error text) set(RunCMake_TEST_FAILED "${text}") return() endmacro() macro(parseGlobalSections arg_out_pre arg_out_post testName) set(out_pre ${arg_out_pre}) set(out_post ${arg_out_post}) set(sln "${RunCMake_TEST_BINARY_DIR}/${testName}.sln") if(NOT EXIST
