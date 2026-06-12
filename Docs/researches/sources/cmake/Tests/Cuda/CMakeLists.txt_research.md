# Research: sources/cmake/Tests/Cuda/CMakeLists.txt

## Purpose
This top-level build script belongs to the local CMake test fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Leans on the `add_cuda_test_macro` command (21 use(s)).
- Leans on the `if` command (2 use(s)).
- Leans on the `endif` command (2 use(s)).
- Leans on the `macro` command.
- Leans on the `add_test_macro` command.
- Leans on the `set_property` command.

## Control flow
- The script runs mostly top-to-bottom through `macro -> add_test_macro -> set_property -> endmacro -> add_cuda_test_macro -> if -> endif -> set` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Integration is through normal script inclusion or directory traversal in the local test tree.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.

## Test/build signals
- Feeds directly into CTest, so success is measured by command exit status and configured test invocations.
