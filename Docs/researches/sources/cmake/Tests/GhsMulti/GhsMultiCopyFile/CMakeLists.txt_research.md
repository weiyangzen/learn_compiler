# Research: sources/cmake/Tests/GhsMulti/GhsMultiCopyFile/CMakeLists.txt

File profile: top-level or nested CMake project file; 30 lines / 836 characters.
Suite context: `GhsMulti`. Generator coverage for Green Hills MULTI project emission and target graph handling.

## Purpose
It is the primary test driver for the `GhsMulti` case, using commands including `cmake_minimum_required, project, set, try_compile, message, if`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, set, try_compile, message, if, endif, else`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `try_compile, if`.

## Dependencies
Dependencies are mostly implicit in CMake itself: built-in commands, generator properties, and whatever toolchain the test enables.

## Integration Points
`sources/cmake/Tests/GhsMulti/GhsMultiCopyFile/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
These tests are tightly coupled to Green Hills project-file formats and can break on generator formatting changes without functional regressions. Nested `try_compile` flows also depend on host toolchain availability, which can mask logic regressions.

## Test/Build Signals
Build/test signals come from CMake commands `try_compile`, which register the scenario or perform nested verification work.
