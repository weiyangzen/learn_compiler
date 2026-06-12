# Research: sources/cmake/Tests/CudaOnly/PDB/CMakeLists.txt

## Purpose
This top-level build script belongs to the CUDA-only p d b fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(CudaOnlyPDB)`.
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.
- Leans on the `add_executable` command.
- Leans on the `set_target_properties` command.
- Leans on the `set` command.
- Leans on the `add_custom_command` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> add_executable -> set_target_properties -> set -> add_custom_command` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- References sibling file `check_pdbs.cmake`.

## Integration points
- Coordinates with local fixture files such as `check_pdbs.cmake`.
- Lives under `sources/cmake/Tests/CudaOnly/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Generated-output paths and byproduct declarations must stay aligned or downstream edges will silently stop rebuilding the right files.

## Test/build signals
- Build-time success depends on generated files, byproducts, or custom steps appearing in the expected locations.
