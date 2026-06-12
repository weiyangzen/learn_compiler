# Research: sources/gcc/gcc/rust/rust-target-def.h

## Purpose
Supplies the default-initializer include fragment for Rust frontend target hooks, bridging Rust target-hook definitions onto GCC's generic target-hook macro system.

## Important APIs/data structures
- Includes `rust/rust-target-hooks-def.h`, `tree.h`, and `hooks.h`.

## Control flow
No runtime behavior exists here. This file is an include fragment used during target-hook structure/default generation.

## Dependencies
- Depends on GCC's target-hook definition machinery and the Rust-specific generated/default hook header path `rust/rust-target-hooks-def.h`.

## Integration points
- Used wherever GCC assembles default hook initializers for the Rust frontend target hook vector.
- Pairs with `rust-target.def` and `rust-target.h`.

## Risks
- Extremely small, but fragile with respect to generated-header paths and GCC hook-macro conventions.

## Test/build signals
- Any mismatch in include paths or hook-macro expectations fails at build time.
