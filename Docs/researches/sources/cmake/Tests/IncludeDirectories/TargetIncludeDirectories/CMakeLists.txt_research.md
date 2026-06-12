# Research: sources/cmake/Tests/IncludeDirectories/TargetIncludeDirectories/CMakeLists.txt

File profile: top-level or nested CMake project file; 180 lines / 8626 characters.
Suite context: `IncludeDirectories`. Include-directory propagation, ordering, and system-include behavior coverage.

## Purpose
It is the primary test driver for the `IncludeDirectories` case, registering targets such as `TargetIncludeDirectories, exe3, copy_includes, TargetIncludeDirectories_C, lib1`; using commands including `cmake_minimum_required, project, macro, file, endmacro, create_header`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, macro, file, endmacro, create_header, set, include_directories` Named targets/tests: `TargetIncludeDirectories, exe3, copy_includes, TargetIncludeDirectories_C, lib1, lib2, lib3, lib4` Referenced includes/sub-build inputs: `lib7 $<$<STREQUAL:$<TARGET_PROPERTY:TYPE>,EXECUTABLE>:lib6>; includes_proxy includes_source_good; includes_proxy LINK_INTERFACE_LIBRARIES includes_source_bad; lib5 libbad libgood`

## Control Flow
Control flow is intentionally short: the file exists to compile, link, or emit a small runtime signal that the surrounding CMake test can validate.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `lib7 $<$<STREQUAL:$<TARGET_PROPERTY:TYPE>,EXECUTABLE>:lib6>; includes_proxy includes_source_good; includes_proxy LINK_INTERFACE_LIBRARIES includes_source_bad; lib5 libbad libgood`.

## Integration Points
`sources/cmake/Tests/IncludeDirectories/TargetIncludeDirectories/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Ordering-sensitive checks can produce platform-specific behavior, especially when compilers normalize system includes differently.

## Test/Build Signals
The file's main signal is successful CMake configure/generate behavior under the intended generator and policy settings.
