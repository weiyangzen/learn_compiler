# Research: sources/cmake/Tests/CustomTransitiveProperties/CMakeLists.txt

## Purpose
This top-level build script belongs to the custom-transitive-properties fixture that inspects transitive custom properties and link interface expansion and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_library(iface1)`.
- Declares target `add_library(iface2)`.
- Declares target `add_library(static1)`.
- Declares target `add_library(object1)`.
- Declares target `add_executable(CustomTransitiveProperties)`.
- Declares target `add_library(iface10)`.
- Leans on the `add_library` command (12 use(s)).
- Leans on the `target_link_libraries` command (12 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> cmake_policy -> project -> add_library -> set_target_properties -> target_link_libraries -> set -> target_compile_definitions` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- References sibling file `check-args.c`.
- References sibling file `check.cmake`.
- References sibling file `main.c`.
- References sibling file `main10.c`.
- References sibling file `main20.c`.

## Integration points
- Coordinates with local fixture files such as `check-args.c`, `check-common.cmake`, `check.cmake`, `main.c`, `main10.c`, `main20.c`.

## Risks
- Generated-output paths and byproduct declarations must stay aligned or downstream edges will silently stop rebuilding the right files.

## Test/build signals
- Build-time success depends on generated files, byproducts, or custom steps appearing in the expected locations.
- Generated files are part of the observed output surface and often compared by follow-up verification scripts.
