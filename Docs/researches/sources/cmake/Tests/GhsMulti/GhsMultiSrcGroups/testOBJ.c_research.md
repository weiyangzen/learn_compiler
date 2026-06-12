# Research: sources/cmake/Tests/GhsMulti/GhsMultiSrcGroups/testOBJ.c

File profile: C or C++ source fixture; 11 lines / 247 characters.
Suite context: `GhsMulti`. Generator coverage for Green Hills MULTI project emission and target graph handling.

## Purpose
This source supports the `GhsMulti` fixture by defining symbols such as `func2a, func3a, func4a, func5a`. The implementation is intentionally small so the test isolates build-graph or toolchain behavior instead of business logic.

## Important APIs/Data Structures
Notable functions/macros in use: `func2a, func3a, func4a, func5a, func6a, func7a, funcOBJ`

## Control Flow
Execution is lightweight and purpose-built for the surrounding test: the file exposes only the minimal control flow needed to compile, link, parse, or validate a specific behavior.

## Dependencies
The file has almost no code-level dependencies; it relies mainly on the enclosing CMake target definition to supply compile and link context.

## Integration Points
`sources/cmake/Tests/GhsMulti/GhsMultiSrcGroups/testOBJ.c` integrates as a fixture source within the `GhsMulti` test tree, giving the surrounding `CMakeLists.txt` files concrete compilation, linkage, or runtime inputs.

## Risks
These tests are tightly coupled to Green Hills project-file formats and can break on generator formatting changes without functional regressions.

## Test/Build Signals
Build/test signals are small and concrete: the file acts as a compile/link fixture for the enclosing test.
