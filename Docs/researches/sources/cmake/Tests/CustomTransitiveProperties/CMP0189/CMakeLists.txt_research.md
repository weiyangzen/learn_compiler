# Research: sources/cmake/Tests/CustomTransitiveProperties/CMP0189/CMakeLists.txt

## Purpose
This top-level build script belongs to the policy-specific custom-transitive-properties fixture that compares OLD and NEW CMP0189 link-interface expansion and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Declares target `add_custom_target(check-CMP0189-OLD)`.
- Declares target `add_custom_target(check-CMP0189-NEW)`.
- Leans on the `set` command (2 use(s)).
- Leans on the `file` command (2 use(s)).
- Leans on the `add_custom_target` command (2 use(s)).
- Leans on the `cmake_policy` command.

## Control flow
- The script runs mostly top-to-bottom through `set -> file -> add_custom_target -> cmake_policy` stages, with `if()` branches gating platform- or generator-specific behavior.

## Dependencies
- References sibling file `check-NEW.cmake`.
- References sibling file `check-OLD.cmake`.

## Integration points
- Coordinates with local fixture files such as `check-NEW.cmake`, `check-OLD.cmake`.
- Lives under `sources/cmake/Tests/CustomTransitiveProperties/CMakeLists.txt` in the broader fixture hierarchy.

## Risks
- Generated-output paths and byproduct declarations must stay aligned or downstream edges will silently stop rebuilding the right files.

## Test/build signals
- Build-time success depends on generated files, byproducts, or custom steps appearing in the expected locations.
- Generated files are part of the observed output surface and often compared by follow-up verification scripts.
