# Research: sources/cmake/Tests/CudaOnly/SeparateCompilationPTX/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only separate compilation p t x fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(CudaPTX)`.
- Declares target `add_executable(CudaOnlySeparateCompilationPTX)`.
- Uses `find_package(CUDAToolkit)` or equivalent toolkit discovery.
- Leans on the `set` command (5 use(s)).
- Leans on the `set_property` command (3 use(s)).
- Leans on the `if` command (3 use(s)).
- Leans on the `endif` command (3 use(s)).
- Leans on the `cmake_minimum_required` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> list -> set -> string -> add_library -> set_property -> find_package` stages, with `if()` branches gating platform- or generator-specific behavior.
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
