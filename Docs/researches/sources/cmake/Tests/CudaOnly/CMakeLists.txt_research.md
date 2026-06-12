# Research: sources/cmake/Tests/CudaOnly/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only regression suite driver for architecture, runtime, PTX, and device-link behaviors and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Leans on the `add_cuda_test_macro` command (27 use(s)).
- Leans on the `set_property` command (3 use(s)).
- Leans on the `set` command (3 use(s)).
- Leans on the `if` command (3 use(s)).
- Leans on the `endif` command (3 use(s)).
- Leans on the `add_test` command (2 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `macro -> add_test_macro -> set_property -> endmacro -> set -> add_cuda_test_macro -> if -> endif` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Integration is through normal script inclusion or directory traversal in the local test tree.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.

## Test/build signals
- Feeds directly into CTest, so success is measured by command exit status and configured test invocations.
