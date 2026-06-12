# Research: sources/cmake/Tests/ImportedSameName/CMakeLists.txt

File profile: top-level or nested CMake project file; 8 lines / 209 characters.
Suite context: `ImportedSameName`. Imported-target name resolution coverage across directories.

## Purpose
It is the primary test driver for the `ImportedSameName` case, registering targets such as `ImportedSameName`; using commands including `cmake_minimum_required, project, add_subdirectory, add_executable, target_link_libraries`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, add_subdirectory, add_executable, target_link_libraries` Named targets/tests: `ImportedSameName` Referenced includes/sub-build inputs: `A; B; ImportedSameName PRIVATE ifaceA ifaceB`

## Control Flow
CMake processes the file top-to-bottom, mostly registering targets, properties, and tests without custom runtime branching.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `A; B; ImportedSameName PRIVATE ifaceA ifaceB`.

## Integration Points
`sources/cmake/Tests/ImportedSameName/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Directory-scope lookup rules are subtle; small layout changes can mask name-collision regressions.

## Test/Build Signals
Build/test signals come from CMake commands `target_link_libraries`, which register the scenario or perform nested verification work.
