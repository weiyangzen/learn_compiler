# Research: sources/cmake/Tests/GhsMulti/GhsMultiObjectLibrary/CMakeLists.txt

File profile: top-level or nested CMake project file; 13 lines / 426 characters.
Suite context: `GhsMulti`. Generator coverage for Green Hills MULTI project emission and target graph handling.

## Purpose
It is the primary test driver for the `GhsMulti` case, registering targets such as `exe1, obj1`; using commands including `cmake_minimum_required, project, add_library, add_executable, if, target_link_options`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, add_library, add_executable, if, target_link_options, endif` Named targets/tests: `exe1, obj1`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `if`.

## Dependencies
Dependencies are mostly implicit in CMake itself: built-in commands, generator properties, and whatever toolchain the test enables.

## Integration Points
`sources/cmake/Tests/GhsMulti/GhsMultiObjectLibrary/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
These tests are tightly coupled to Green Hills project-file formats and can break on generator formatting changes without functional regressions.

## Test/Build Signals
The file's main signal is successful CMake configure/generate behavior under the intended generator and policy settings.
