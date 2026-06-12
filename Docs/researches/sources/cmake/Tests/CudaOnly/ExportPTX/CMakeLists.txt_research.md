# Research: sources/cmake/Tests/CudaOnly/ExportPTX/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only export p t x fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(CudaPTX)`.
- Declares target `add_executable(CudaOnlyExportPTX)`.
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Leans on the `set` command (4 use(s)).
- Leans on the `if` command (3 use(s)).
- Leans on the `endif` command (3 use(s)).
- Leans on the `target_compile_definitions` command (2 use(s)).
- Leans on the `set_property` command (2 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> list -> string -> add_library -> target_compile_definitions -> set_property -> file` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- Depends on package/toolkit `CUDAToolkit` being discoverable.

## Integration points
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- It deliberately turns mismatches into `message(FATAL_ERROR)` failures, so even small environment drift stops the fixture immediately.
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.
- Generated-output paths and byproduct declarations must stay aligned or downstream edges will silently stop rebuilding the right files.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
- Build-time success depends on generated files, byproducts, or custom steps appearing in the expected locations.
- Generated files are part of the observed output surface and often compared by follow-up verification scripts.
