# Research: sources/cmake/Tests/ComplexOneConfig/Library/CMakeLists.txt

## Purpose
This top-level build script belongs to the one-config Complex library fixture covering static/shared libraries, custom commands, and preprocessing and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(create_file)`.
- Declares target `add_library(CMakeTestLibrary)`.
- Declares target `add_library(CMakeTestLibraryShared)`.
- Declares target `add_library(CMakeTestCLibraryShared)`.
- Declares target `add_library(CMakeTestLinkStatic)`.
- Declares target `add_library(CMakeTestLinkShared)`.
- Leans on the `add_library` command (7 use(s)).
- Leans on the `if` command (7 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `remove_definitions -> set -> add_executable -> set_target_properties -> aux_source_directory -> remove -> add_library -> if` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- References sibling file `TestLink.c`.
- References sibling file `create_file.cxx`.
- References sibling file `empty.h`.
- References sibling file `notInAllLib.cxx`.
- References sibling file `testConly.c`.
- References sibling file `test_preprocess.cmake`.

## Integration points
- Coordinates with local fixture files such as `TestLink.c`, `create_file.cxx`, `empty.h`, `file2.cxx`, `file2.h`, `notInAllLib.cxx`.
- Lives under `sources/cmake/Tests/ComplexOneConfig/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.
- Generated-output paths and byproduct declarations must stay aligned or downstream edges will silently stop rebuilding the right files.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
- Build-time success depends on generated files, byproducts, or custom steps appearing in the expected locations.
