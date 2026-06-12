# Research: sources/cmake/Tests/IncludeDirectories/SystemIncludeDirectories/CMakeLists.txt

File profile: top-level or nested CMake project file; 89 lines / 2876 characters.
Suite context: `IncludeDirectories`. Include-directory propagation, ordering, and system-include behavior coverage.

## Purpose
It is the primary test driver for the `IncludeDirectories` case, registering targets such as `systemlib, upstream, config_specific, consumer, iface`; using commands including `cmake_minimum_required, project, add_library, target_include_directories, function, if`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, add_library, target_include_directories, function, if, target_compile_options, else` Named targets/tests: `systemlib, upstream, config_specific, consumer, iface, imported_consumer, imported_consumer2, somelib` Referenced includes/sub-build inputs: `upstream LINK_PUBLIC systemlib; consumer upstream config_specific; imported_consumer iface; imported_consumer2 imported_consumer; otherlib PUBLIC somelib`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `function, if`.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `upstream LINK_PUBLIC systemlib; consumer upstream config_specific; imported_consumer iface; imported_consumer2 imported_consumer; otherlib PUBLIC somelib`.

## Integration Points
`sources/cmake/Tests/IncludeDirectories/SystemIncludeDirectories/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Ordering-sensitive checks can produce platform-specific behavior, especially when compilers normalize system includes differently. Nested `try_compile` flows also depend on host toolchain availability, which can mask logic regressions.

## Test/Build Signals
Build/test signals come from CMake commands `target_link_libraries`, which register the scenario or perform nested verification work.
