# Research: sources/cmake/Tests/GhsMulti/GhsMultiLinkTestSub/sub_exe/exe1.h

File profile: C or C++ header fixture; 6 lines / 150 characters.
Suite context: `GhsMulti`. Generator coverage for Green Hills MULTI project emission and target graph handling.

## Purpose
This header supports the `GhsMulti` test fixture and exposes symbols such as `func2a, func3a, func4a, func5a`. It exists so dependent translation units can model a specific include, interface, or linkage scenario.

## Important APIs/Data Structures
Notable functions/macros in use: `func2a, func3a, func4a, func5a, func6a, func7a`

## Control Flow
The header contributes declarations and compile-time structure; execution order is determined by the translation units that include it.

## Dependencies
The file has almost no code-level dependencies; it relies mainly on the enclosing CMake target definition to supply compile and link context.

## Integration Points
`sources/cmake/Tests/GhsMulti/GhsMultiLinkTestSub/sub_exe/exe1.h` integrates as a fixture source within the `GhsMulti` test tree, giving the surrounding `CMakeLists.txt` files concrete compilation, linkage, or runtime inputs.

## Risks
These tests are tightly coupled to Green Hills project-file formats and can break on generator formatting changes without functional regressions.

## Test/Build Signals
The file primarily contributes fixture data, so its signal is whether the enclosing `GhsMulti` test consumes it successfully.
