# Research: sources/cmake/Tests/InterfaceLibrary/headerdir/CMakeLists.txt

File profile: top-level or nested CMake project file; 22 lines / 705 characters.
Suite context: `InterfaceLibrary`. Interface library propagation, source exposure, and imported-usage coverage.

## Purpose
It is the primary test driver for the `InterfaceLibrary` case, registering targets such as `headeriface, iface_genheader, headeriface_gen`; using commands including `set, add_library, add_custom_target, add_dependencies, add_custom_command`. The file exists to encode an expected build-graph or policy behavior rather than application logic.

## Important APIs/Data Structures
Key CMake commands: `set, add_library, add_custom_target, add_dependencies, add_custom_command` Named targets/tests: `headeriface, iface_genheader, headeriface_gen`

## Control Flow
CMake processes the file top-to-bottom, mostly registering targets, properties, and tests without custom runtime branching.

## Dependencies
Dependencies are mostly implicit in CMake itself: built-in commands, generator properties, and whatever toolchain the test enables.

## Integration Points
`sources/cmake/Tests/InterfaceLibrary/headerdir/CMakeLists.txt` integrates through CMake/CTest registration: it declares targets, nested builds, or post-build checks that the broader test harness invokes.

## Risks
Interface-only propagation often fails silently until a consumer target materializes the usage requirements.

## Test/Build Signals
The file's main signal is successful CMake configure/generate behavior under the intended generator and policy settings.
