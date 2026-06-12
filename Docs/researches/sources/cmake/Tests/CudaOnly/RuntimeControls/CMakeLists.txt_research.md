# Research: sources/cmake/Tests/CudaOnly/RuntimeControls/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only runtime controls fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(UsesNoCudaRT)`.
- Declares target `add_library(UsesStaticCudaRT)`.
- Declares target `add_executable(CudaOnlyRuntimeControls)`.
- Leans on the `set` command (6 use(s)).
- Leans on the `if` command (5 use(s)).
- Leans on the `endif` command (5 use(s)).
- Leans on the `add_custom_command` command (3 use(s)).
- Leans on the `add_library` command (2 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> if -> set -> else -> include -> message -> list_prerequisites` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- Includes helper script or module `GetPrerequisites`.
- References sibling file `no_runtime.cmake`.
- References sibling file `uses_static_runtime.cmake`.
- References sibling file `verify_runtime.cmake`.

## Integration points
- Coordinates with local fixture files such as `no_runtime.cmake`, `uses_static_runtime.cmake`, `verify_runtime.cmake`.
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.
- Generated-output paths and byproduct declarations must stay aligned or downstream edges will silently stop rebuilding the right files.

## Test/build signals
- Build-time success depends on generated files, byproducts, or custom steps appearing in the expected locations.
