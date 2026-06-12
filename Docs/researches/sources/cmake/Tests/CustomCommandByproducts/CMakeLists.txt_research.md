# Research: sources/cmake/Tests/CustomCommandByproducts/CMakeLists.txt

## Purpose
This top-level build script belongs to the custom-command byproduct fixture that checks build graph edges for generated outputs and external projects and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_custom_target(Producer2)`.
- Declares target `add_custom_target(Producer3_4)`.
- Declares target `add_executable(ProducerExe5_6_7)`.
- Declares target `add_executable(ProducerExe9)`.
- Declares target `add_custom_target(Producer9)`.
- Declares target `add_library(ExternalLibrary)`.
- Leans on the `add_custom_command` command (8 use(s)).
- Leans on the `set` command (7 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> add_custom_command -> add_custom_target -> add_executable -> get_property -> if -> set` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- Includes helper script or module `ExternalProject`.
- Includes helper script or module `ExternalProject`.
- Includes helper script or module `ExternalProject`.
- References sibling file `CustomCommandByproducts.c`.
- References sibling file `ExternalLibraryByproducts.c`.
- References sibling file `ProducerExe.c`.

## Integration points
- Coordinates with local fixture files such as `CustomCommandByproducts.c`, `ExternalLibraryByproducts.c`, `ProducerExe.c`.

## Risks
- Network/download behavior and external source layout are part of the contract, making the fixture sensitive to upstream availability and cache state.
- Generated-output paths and byproduct declarations must stay aligned or downstream edges will silently stop rebuilding the right files.

## Test/build signals
- Build-time success depends on generated files, byproducts, or custom steps appearing in the expected locations.
