# Research: sources/cmake/Tests/ComplexOneConfig/CMakeLists.txt

## Purpose
This top-level build script belongs to the one-config Complex top-level regression fixture and defines the targets, generated artifacts, and assertions that make the fixture meaningful.

## Important APIs/data structures
- Leans on the `set` command (34 use(s)).
- Leans on the `if` command (28 use(s)).
- Leans on the `endif` command (28 use(s)).
- Leans on the `message` command (17 use(s)).
- Leans on the `string` command (10 use(s)).
- Leans on the `else` command (7 use(s)).

## Control flow
- The script runs mostly top-to-bottom through `cmake_minimum_required -> project -> set -> string -> set_property -> macro -> if -> message` stages, with `if()` branches gating platform- or generator-specific behavior.
- Its main side effects come from generated files or spawned build/test actions rather than from variable assignments alone.

## Dependencies
- Includes helper script or module `${Complex_SOURCE_DIR}/VarTests.cmake`.
- Includes helper script or module `fileshouldnotbehere`.
- References sibling file `VarTests.cmake`.

## Integration points
- Coordinates with local fixture files such as `VarTests.cmake`.

## Risks
- It deliberately turns mismatches into `message(FATAL_ERROR)` failures, so even small environment drift stops the fixture immediately.
- Multiple platform-specific branches mean behavior can diverge substantially across generators and toolchains.

## Test/build signals
- Contains explicit configure-time hard-failure diagnostics.
