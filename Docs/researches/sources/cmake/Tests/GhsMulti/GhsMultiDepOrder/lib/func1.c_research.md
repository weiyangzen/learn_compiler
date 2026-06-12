# Research: sources/cmake/Tests/GhsMulti/GhsMultiDepOrder/lib/func1.c

File profile: C or C++ source fixture; 17 lines / 164 characters.
Suite context: `GhsMulti`. Generator coverage for Green Hills MULTI project emission and target graph handling.

## Purpose
This source supports the `GhsMulti` fixture by defining symbols such as `func1, func2, func3`. The implementation is intentionally small so the test isolates build-graph or toolchain behavior instead of business logic.

## Important APIs/Data Structures
Included headers: `lib1.h, proto1.h` Notable functions/macros in use: `func1, func2, func3`

## Control Flow
Execution is lightweight and purpose-built for the surrounding test: the file exposes only the minimal control flow needed to compile, link, parse, or validate a specific behavior.

## Dependencies
Direct dependencies are the included headers `lib1.h, proto1.h` plus the build-system target relationships established by the surrounding test.

## Integration Points
`sources/cmake/Tests/GhsMulti/GhsMultiDepOrder/lib/func1.c` integrates as a fixture source within the `GhsMulti` test tree, giving the surrounding `CMakeLists.txt` files concrete compilation, linkage, or runtime inputs.

## Risks
These tests are tightly coupled to Green Hills project-file formats and can break on generator formatting changes without functional regressions.

## Test/Build Signals
Build/test signals are small and concrete: the file acts as a compile/link fixture for the enclosing test.
