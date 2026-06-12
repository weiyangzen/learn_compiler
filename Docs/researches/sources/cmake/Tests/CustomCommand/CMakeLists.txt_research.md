# Research: sources/cmake/Tests/CustomCommand/CMakeLists.txt

## Purpose
This top-level build script belongs to the broad custom-command regression fixture for generated sources, wrapper tools, command quoting, and build-event ordering and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(generator)`.
- Declares target `add_executable(wrapper)`.
- Declares target `add_custom_target(TDocument)`.
- Declares target `add_custom_target(doc3Post)`.
- Declares target `add_executable(CustomCommand)`.
- Declares target `add_executable(CustomCommandUsingTargetTest)`.
- Leans on the `add_custom_command` command (34 use(s)).
- Leans on the `set` command (17 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> add_subdirectory -> if -> set -> endif -> add_executable -> add_custom_command` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- References sibling file `check_mark.cmake`.
- References sibling file `compare_options.cmake`.
- References sibling file `empty_command.cxx`.
- References sibling file `gen_redirect_in.c`.
- References sibling file `generator.cxx`.
- References sibling file `mac_fw.c`.

## Integration points
- Coordinates with local fixture files such as `check_mark.cmake`, `compare_options.cmake`, `empty_command.cxx`, `gen_redirect_in.c`, `generator.cxx`, `mac_fw.c`.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.
- Generated-output paths and byproduct declarations must stay aligned or downstream edges will silently stop rebuilding the right files.

## Test/build signals
- Feeds directly into CTest, so success is measured by command exit status and configured test invocations.
- Build-time success depends on generated files, byproducts, or custom steps appearing in the expected locations.
