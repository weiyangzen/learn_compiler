# Research: sources/cmake/Tests/IncludeDirectories/SystemIncludeDirectories/consumer.cpp

File profile: C or C++ source fixture; 9 lines / 91 characters.
Suite context: `IncludeDirectories`. Include-directory propagation, ordering, and system-include behavior coverage.

## Purpose
This source supports the `IncludeDirectories` fixture by defining symbols such as `consumer, upstream`. The implementation is intentionally small so the test isolates build-graph or toolchain behavior instead of business logic.

## Important APIs/Data Structures
Included headers: `config_iface.h, upstream.h` Notable functions/macros in use: `consumer, upstream`

## Control Flow
Execution is lightweight and purpose-built for the surrounding test: the file exposes only the minimal control flow needed to compile, link, parse, or validate a specific behavior.

## Dependencies
Direct dependencies are the included headers `config_iface.h, upstream.h` plus the build-system target relationships established by the surrounding test.

## Integration Points
`sources/cmake/Tests/IncludeDirectories/SystemIncludeDirectories/consumer.cpp` integrates as a fixture source within the `IncludeDirectories` test tree, giving the surrounding `CMakeLists.txt` files concrete compilation, linkage, or runtime inputs.

## Risks
Ordering-sensitive checks can produce platform-specific behavior, especially when compilers normalize system includes differently.

## Test/Build Signals
Build/test signals are small and concrete: the file acts as a compile/link fixture for the enclosing test.
