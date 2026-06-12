# Research: sources/cmake/Tests/CustomCommandWorkingDirectory/CMakeLists.txt

## Purpose
This top-level build script belongs to the working-directory fixture that verifies custom commands run relative to the declared source directory and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(working)`.
- Declares target `add_executable(working2)`.
- Declares target `add_executable(workinggenex)`.
- Leans on the `add_custom_command` command (3 use(s)).
- Leans on the `add_executable` command (3 use(s)).
- Leans on the `add_custom_target` command (3 use(s)).
- Leans on the `add_dependencies` command (3 use(s)).
- Leans on the `file` command (2 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> add_custom_command -> set_source_files_properties -> add_executable -> add_custom_target -> add_dependencies -> file` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- References sibling file `customTarget.c`.

## Integration points
- Coordinates with local fixture files such as `customTarget.c`.

## Risks
- Generated-output paths and byproduct declarations must stay aligned or downstream edges will silently stop rebuilding the right files.

## Test/build signals
- Build-time success depends on generated files, byproducts, or custom steps appearing in the expected locations.
