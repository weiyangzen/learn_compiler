# Research: sources/cmake/Tests/RunCMake/target_link_libraries-ALIAS/RunCMakeTest.cmake

## Purpose
Harness for linking through ALIAS targets across directory scopes.

## Important APIs/Data Structures
Uses `RunCMake` to configure the alias-target scenario rooted in sibling `CMakeLists.txt` files and C sources.

## Control Flow
The file dispatches the alias-target suite, after which subdirectory scripts define aliases, libraries, and the final executable link graph.

## Dependencies
Depends on the shared RunCMake helpers plus sibling `CMakeLists.txt` and C sources.

## Integration Points
Exercises ALIAS-target link resolution within the generic RunCMake infrastructure.

## Risks
Directory-scope alias rules are easy to regress because they depend on where targets are declared relative to consumers.

## Test/Build Signals
Integration-heavy signal because the scenario spans multiple directories and real C targets.
