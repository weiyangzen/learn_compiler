# Research: sources/cmake/Tests/GhsMulti/GhsMultiMultipleProjects/verify.cmake

File profile: CMake helper script; 38 lines / 1014 characters.
Suite context: `GhsMulti`. Generator coverage for Green Hills MULTI project emission and target graph handling.

## Purpose
It is a helper CMake script, using commands including `function, unset, find_file, if, message, else`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `function, unset, find_file, if, message, else, endif, endfunction`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `function, if`.

## Dependencies
Dependencies are mostly implicit in CMake itself: built-in commands, generator properties, and whatever toolchain the test enables.

## Integration Points
`sources/cmake/Tests/GhsMulti/GhsMultiMultipleProjects/verify.cmake` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
These tests are tightly coupled to Green Hills project-file formats and can break on generator formatting changes without functional regressions.

## Test/Build Signals
The file's main signal is successful CMake configure/generate behavior under the intended generator and policy settings.
