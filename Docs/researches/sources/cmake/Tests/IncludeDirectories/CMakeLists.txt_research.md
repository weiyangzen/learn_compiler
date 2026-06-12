# Research: sources/cmake/Tests/IncludeDirectories/CMakeLists.txt

File profile: top-level or nested CMake project file; 209 lines / 9021 characters.
Suite context: `IncludeDirectories`. Include-directory propagation, ordering, and system-include behavior coverage.

## Purpose
It is the primary test driver for the `IncludeDirectories` case, registering targets such as `IncludeDirectories, ordertest6_systemexe, ordertest, ordertest2, ordertest2_userlib`; using commands including `cmake_minimum_required, if, cmake_policy, endif, project, OR`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, if, cmake_policy, endif, project, OR, AND, set` Named targets/tests: `IncludeDirectories, ordertest6_systemexe, ordertest, ordertest2, ordertest2_userlib, ordertest3_systemlib, ordertest3_userlib, ordertest3` Referenced includes/sub-build inputs: `CheckCXXCompilerFlag; SystemIncludeDirectories; SystemIncludeDirectoriesPerLang; StandardIncludeDirectories; TargetIncludeDirectories; ordertest2 PRIVATE ordertest2_userlib`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `if, execute_process`.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `CheckCXXCompilerFlag; SystemIncludeDirectories; SystemIncludeDirectoriesPerLang; StandardIncludeDirectories; TargetIncludeDirectories; ordertest2 PRIVATE ordertest2_userlib; ordertest3 PRIVATE ordertest3_systemlib ordertest3_userlib; ordertest4 PRIVATE ordertest4_userlib`.

## Integration Points
`sources/cmake/Tests/IncludeDirectories/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Ordering-sensitive checks can produce platform-specific behavior, especially when compilers normalize system includes differently.

## Test/Build Signals
Build/test signals come from CMake commands `execute_process`, which register the scenario or perform nested verification work.
