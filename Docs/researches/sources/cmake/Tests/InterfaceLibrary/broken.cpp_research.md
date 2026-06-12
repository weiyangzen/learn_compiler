# Research: sources/cmake/Tests/InterfaceLibrary/broken.cpp

File profile: C or C++ source fixture; 2 lines / 15 characters.
Suite context: `InterfaceLibrary`. Interface library propagation, source exposure, and imported-usage coverage.

## Purpose
This file is a minimal source fixture for the `InterfaceLibrary` suite, included primarily so the build system has concrete inputs to compile, archive, or link.

## Important APIs/Data Structures
The file uses only a minimal set of C/C++ symbols, keeping the test focused on compilation or linkage side effects.

## Control Flow
Execution is lightweight and purpose-built for the surrounding test: the file exposes only the minimal control flow needed to compile, link, parse, or validate a specific behavior.

## Dependencies
The file has almost no code-level dependencies; it relies mainly on the enclosing CMake target definition to supply compile and link context.

## Integration Points
`sources/cmake/Tests/InterfaceLibrary/broken.cpp` integrates as a fixture source within the `InterfaceLibrary` test tree, giving the surrounding `CMakeLists.txt` files concrete compilation, linkage, or runtime inputs.

## Risks
Interface-only propagation often fails silently until a consumer target materializes the usage requirements.

## Test/Build Signals
Build/test signals are small and concrete: the file acts as a compile/link fixture for the enclosing test.
