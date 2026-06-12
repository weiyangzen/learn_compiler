# Research: sources/cmake/Tests/CustomCommand/GeneratorInExtraDir/CMakeLists.txt

## Purpose
This top-level build script belongs to the extra-subdirectory generator fixture used to resolve target names in custom commands and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(generator_extern)`.
- Declares target `add_executable(dummy_generator)`.
- Leans on the `add_executable` command (2 use(s)).
- Leans on the `add_definitions` command.
- Leans on the `set_target_properties` command.

## Control flow
- The script runs mostly top-to-bottom through `add_definitions -> add_executable -> set_target_properties` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- Depends primarily on standard CMake commands and variables available in the configured test environment.

## Integration points
- Lives under `sources/cmake/Tests/CustomCommand/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Generated-output paths and byproduct declarations must stay aligned or downstream edges will silently stop rebuilding the right files.

## Test/build signals
- Build-time success depends on generated files, byproducts, or custom steps appearing in the expected locations.
