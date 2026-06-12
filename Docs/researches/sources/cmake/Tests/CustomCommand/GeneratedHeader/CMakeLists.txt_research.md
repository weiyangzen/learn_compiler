# Research: sources/cmake/Tests/CustomCommand/GeneratedHeader/CMakeLists.txt

## Purpose
This top-level build script belongs to the generated-header fixture used by the broader CustomCommand test and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(GeneratedHeader)`.
- Leans on the `set` command.
- Leans on the `add_custom_command` command.
- Leans on the `add_library` command.

## Control flow
- The script runs mostly top-to-bottom through `set -> add_custom_command -> add_library` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- References sibling file `main.cpp`.

## Integration points
- Coordinates with local fixture files such as `main.cpp`.
- Lives under `sources/cmake/Tests/CustomCommand/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Generated-output paths and byproduct declarations must stay aligned or downstream edges will silently stop rebuilding the right files.

## Test/build signals
- Build-time success depends on generated files, byproducts, or custom steps appearing in the expected locations.
