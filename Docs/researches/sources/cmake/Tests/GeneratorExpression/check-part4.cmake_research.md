# Research: sources/cmake/Tests/GeneratorExpression/check-part4.cmake

File profile: CMake helper script; 38 lines / 1082 characters.
Suite context: `GeneratorExpression`. Regression coverage for generator-expression expansion and target-property evaluation.

## Purpose
It is a helper CMake script, using commands including `include, if, string, endif, check, elseif`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `include, if, string, endif, check, elseif, else` Referenced includes/sub-build inputs: `${CMAKE_CURRENT_LIST_DIR}/check-common.cmake`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `if`.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `${CMAKE_CURRENT_LIST_DIR}/check-common.cmake`.

## Integration Points
`sources/cmake/Tests/GeneratorExpression/check-part4.cmake` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Behavior is generator- and configuration-sensitive, so assertions can drift when policies or escaping rules change.

## Test/Build Signals
The file's main signal is successful CMake configure/generate behavior under the intended generator and policy settings.
