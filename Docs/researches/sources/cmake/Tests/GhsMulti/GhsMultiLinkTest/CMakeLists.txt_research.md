# Research: sources/cmake/Tests/GhsMulti/GhsMultiLinkTest/CMakeLists.txt

File profile: top-level or nested CMake project file; 95 lines / 2857 characters.
Suite context: `GhsMulti`. Generator coverage for Green Hills MULTI project emission and target graph handling.

## Purpose
It is the primary test driver for the `GhsMulti` case, using commands including `cmake_minimum_required, project, message, configure_file, file, try_compile`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, message, configure_file, file, try_compile, if, endif` Referenced includes/sub-build inputs: `${CMAKE_CURRENT_SOURCE_DIR}/CMakeLists.txt.in; ${CMAKE_CURRENT_SOURCE_DIR}/exe1.c`

## Control Flow
The file is declarative rather than imperative; CMake evaluates commands in source order and conditionals or loops, when present, gate which targets and checks are registered.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `${CMAKE_CURRENT_SOURCE_DIR}/CMakeLists.txt.in; ${CMAKE_CURRENT_SOURCE_DIR}/exe1.c`.

## Integration Points
`sources/cmake/Tests/GhsMulti/GhsMultiLinkTest/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
These tests are tightly coupled to Green Hills project-file formats and can break on generator formatting changes without functional regressions. Nested `try_compile` flows also depend on host toolchain availability, which can mask logic regressions.

## Test/Build Signals
Build/test signals come from CMake commands `configure_file, try_compile`, which register the scenario or perform nested verification work.
