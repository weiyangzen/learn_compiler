# Research: sources/cmake/Tests/ConfigSources/CMakeLists.txt

## Purpose
This top-level build script belongs to the configuration-specific source selection fixture that stresses generator expressions, byproducts, and per-config interface sources and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_custom_target(custom4)`.
- Declares target `add_library(Custom)`.
- Declares target `add_library(iface)`.
- Declares target `add_executable(ConfigSources)`.
- Declares target `add_library(iface_debug)`.
- Declares target `add_library(iface_other)`.
- Leans on the `add_library` command (10 use(s)).
- Leans on the `add_custom_command` command (7 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> get_property -> if -> set -> endif -> project -> string -> file` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- References sibling file `iface_debug_src.cpp`.
- References sibling file `iface_other_src.cpp`.
- References sibling file `iface_src.cpp`.
- References sibling file `main.cpp`.
- References sibling file `main_debug.cpp`.
- References sibling file `main_one_config.cpp`.

## Integration points
- Coordinates with local fixture files such as `iface.h`, `iface_debug_src.cpp`, `iface_other_src.cpp`, `iface_src.cpp`, `main.cpp`, `main_debug.cpp`.

## Risks
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.
- Generated-output paths and byproduct declarations must stay aligned or downstream edges will silently stop rebuilding the right files.

## Test/build signals
- Build-time success depends on generated files, byproducts, or custom steps appearing in the expected locations.
- Generated files are part of the observed output surface and often compared by follow-up verification scripts.
