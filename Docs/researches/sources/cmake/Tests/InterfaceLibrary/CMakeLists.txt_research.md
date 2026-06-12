# Research: sources/cmake/Tests/InterfaceLibrary/CMakeLists.txt

File profile: top-level or nested CMake project file; 87 lines / 2979 characters.
Suite context: `InterfaceLibrary`. Interface library propagation, source exposure, and imported-usage coverage.

## Purpose
It is the primary test driver for the `InterfaceLibrary` case, registering targets such as `InterfaceLibrary, sharedlibtestexe, exec_whitelist, map_config, iface_nodepends`; using commands including `cmake_minimum_required, project, set, get_property, if, endif`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `cmake_minimum_required, project, set, get_property, if, endif, add_library, target_compile_definitions` Named targets/tests: `InterfaceLibrary, sharedlibtestexe, exec_whitelist, map_config, iface_nodepends, imp::iface, objlib, iface_objlib` Referenced includes/sub-build inputs: `headerdir; ifacedir; libsdir; excluded; intermediate INTERFACE iface_objlib; InterfaceLibrary iface_nodepends headeriface iface_genheader subiface intermediate item_iface item_fake # ensure that 'item_real' is ordered in place of item_iface`

## Control Flow
CMake processes the script top-to-bottom, with notable control points through `if`.

## Dependencies
Dependencies are expressed through included modules, subdirectories, referenced sources, and nested build inputs such as `headerdir; ifacedir; libsdir; excluded; intermediate INTERFACE iface_objlib; InterfaceLibrary iface_nodepends headeriface iface_genheader subiface intermediate item_iface item_fake # ensure that 'item_real' is ordered in place of item_iface; sharedlibtestexe shared_iface imported::iface; iface_broken INTERFACE broken`.

## Integration Points
`sources/cmake/Tests/InterfaceLibrary/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Interface-only propagation often fails silently until a consumer target materializes the usage requirements.

## Test/Build Signals
Build/test signals come from CMake commands `target_link_libraries`, which register the scenario or perform nested verification work.
