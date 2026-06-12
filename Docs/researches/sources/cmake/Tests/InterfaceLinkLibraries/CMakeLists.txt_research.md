# Research: sources/cmake/Tests/InterfaceLinkLibraries/CMakeLists.txt

File profile: top-level or nested CMake project file; 68 lines / 3906 characters.
Suite context: `InterfaceLinkLibraries`. Legacy and policy-sensitive link-interface propagation coverage.

## Purpose
It is the primary test driver for the `InterfaceLinkLibraries` case, registering targets such as `shared_test, static_test, shared_private_test, InterfaceLinkLibraries, use_foo_link_only_CMP0131_OLD`; using commands including `cmake_minimum_required, project, add_library, target_compile_definitions, set_property, add_executable`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, add_library, target_compile_definitions, set_property, add_executable, target_link_libraries, cmake_policy` Named targets/tests: `shared_test, static_test, shared_private_test, InterfaceLinkLibraries, use_foo_link_only_CMP0131_OLD, use_foo_link_only_CMP0131_NEW, foo_shared, bar_shared` Referenced includes/sub-build inputs: `use_foo_link_only_CMP0131_OLD PRIVATE "$<LINK_ONLY:foo_link_only>"; use_foo_link_only_CMP0131_NEW PRIVATE "$<LINK_ONLY:foo_link_only>"`

## Control Flow
CMake processes the file top-to-bottom, mostly registering targets, properties, and tests without custom runtime branching.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `use_foo_link_only_CMP0131_OLD PRIVATE "$<LINK_ONLY:foo_link_only>"; use_foo_link_only_CMP0131_NEW PRIVATE "$<LINK_ONLY:foo_link_only>"`.

## Integration Points
`sources/cmake/Tests/InterfaceLinkLibraries/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Link-interface semantics interact with generator and policy behavior; failures may appear only on specific linkers.

## Test/Build Signals
Build/test signals come from CMake commands `target_link_libraries`, which register the scenario or perform nested verification work.
