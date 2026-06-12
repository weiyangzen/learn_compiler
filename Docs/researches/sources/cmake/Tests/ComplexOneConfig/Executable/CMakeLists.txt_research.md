# Research: sources/cmake/Tests/ComplexOneConfig/Executable/CMakeLists.txt

## Purpose
This top-level build script belongs to the one-config Complex executable fixture covering generated headers, compile flags, build events, and EXCLUDE_FROM_ALL behavior and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(ExeImportedTarget)`.
- Declares target `add_executable(A)`.
- Declares target `add_executable(complex)`.
- Declares target `add_executable(complex.file)`.
- Declares target `add_executable(notInAllExe)`.
- Declares target `add_custom_target(notInAllCustom)`.
- Leans on the `if` command (11 use(s)).
- Leans on the `endif` command (11 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `string -> add_library -> if -> message -> endif -> set -> link_libraries -> set_source_files_properties` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- Includes helper script or module `Included.cmake`.
- References sibling file `A.cxx`.
- References sibling file `A.h`.
- References sibling file `A.hh`.
- References sibling file `A.txt`.
- References sibling file `Included.cmake`.
- References sibling file `complex.cxx`.

## Integration points
- Coordinates with local fixture files such as `A.cxx`, `A.h`, `A.hh`, `A.txt`, `Included.cmake`, `complex.cxx`.
- Lives under `sources/cmake/Tests/ComplexOneConfig/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- It deliberately turns mismatches into `message(FATAL_ERROR)` failures, so even small environment drift stops the fixture immediately.
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.
- Generated-output paths and byproduct declarations must stay aligned or downstream edges will silently stop rebuilding the right files.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
- Build-time success depends on generated files, byproducts, or custom steps appearing in the expected locations.
