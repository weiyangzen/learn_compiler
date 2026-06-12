# Research: sources/cmake/Tests/GhsMulti/GhsMultiIntegrity/GhsMultiIntegrityMonolith/kernel.c

File profile: C or C++ source fixture; 15 lines / 448 characters.
Suite context: `GhsMulti`. Generator coverage for Green Hills MULTI project emission and target graph handling.

## Purpose
This translation unit provides a small executable endpoint for the `GhsMulti` suite. Its job is usually to compile and link under a particular set of target properties so the build system can validate configuration behavior.

## Important APIs/Data Structures
Included headers: `INTEGRITY.h, boottable.h` Notable functions/macros in use: `main, Exit`

## Control Flow
Control flow is intentionally short: the file exists to compile, link, or emit a small runtime signal that the surrounding CMake test can validate.

## Dependencies
Direct dependencies are the included headers `INTEGRITY.h, boottable.h` plus the build-system target relationships established by the surrounding test.

## Integration Points
`sources/cmake/Tests/GhsMulti/GhsMultiIntegrity/GhsMultiIntegrityMonolith/kernel.c` integrates as a fixture source within the `GhsMulti` test tree, giving the surrounding `CMakeLists.txt` files concrete compilation, linkage, or runtime inputs.

## Risks
These tests are tightly coupled to Green Hills project-file formats and can break on generator formatting changes without functional regressions.

## Test/Build Signals
Build/test signals are small and concrete: the file compiles into an executable entry point.
