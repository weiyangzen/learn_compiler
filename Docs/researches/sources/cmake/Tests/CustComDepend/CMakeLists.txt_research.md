# Research: sources/cmake/Tests/CustComDepend/CMakeLists.txt

## Purpose
This top-level build script belongs to the custom-command dependency fixture that generates a source file by running a freshly built executable and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_executable(foo)`.
- Declares target `add_library(bar)`.
- Leans on the `cmake_minimum_required` command.
- Leans on the `project` command.
- Leans on the `include_directories` command.
- Leans on the `add_definitions` command.
- Leans on the `set` command.
- Leans on the `add_executable` command.

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> include_directories -> add_definitions -> set -> add_executable -> add_custom_command -> add_library` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- References sibling file `foo.cxx`.

## Integration points
- Coordinates with local fixture files such as `bar.h`, `foo.cxx`.

## Risks
- Generated-output paths and byproduct declarations must stay aligned or downstream edges will silently stop rebuilding the right files.

## Test/build signals
- Build-time success depends on generated files, byproducts, or custom steps appearing in the expected locations.
