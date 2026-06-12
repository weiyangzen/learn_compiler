# Research: sources/cmake/Tests/InterfaceLinkLibraries/use_foo_link_only.c

File profile: C or C++ source fixture; 16 lines / 283 characters.
Suite context: `InterfaceLinkLibraries`. Legacy and policy-sensitive link-interface propagation coverage.

## Purpose
This file contributes runtime assertions for the `InterfaceLinkLibraries` suite, encoding observable behavior that the surrounding CTest job should execute.

## Important APIs/Data Structures
Notable functions/macros in use: `foo_link_only, main`

## Control Flow
Control flow is intentionally short: the file exists to compile, link, or emit a small runtime signal that the surrounding CMake test can validate.

## Dependencies
The file has almost no code-level dependencies; it relies mainly on the enclosing CMake target definition to supply compile and link context.

## Integration Points
`sources/cmake/Tests/InterfaceLinkLibraries/use_foo_link_only.c` integrates as a fixture source within the `InterfaceLinkLibraries` test tree, giving the surrounding `CMakeLists.txt` files concrete compilation, linkage, or runtime inputs.

## Risks
Link-interface semantics interact with generator and policy behavior; failures may appear only on specific linkers.

## Test/Build Signals
Build/test signals are small and concrete: the file compiles into an executable entry point, contains runtime assertions.
