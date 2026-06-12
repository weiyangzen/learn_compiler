# Research: sources/gcc/gcc/rust/checks/errors/feature/rust-feature-defs-rfl.h

## Purpose
This small generated-adjacent header injects repository-local Rust-for-Linux feature definitions that are not present in the upstream Rust version targeted by GCC Rust.

## Important APIs/Data Structures
- Currently contributes one `FEATURE_ACTIVE` macro entry for `extended_key_value_attributes`.

## Control Flow
- It is included at the top of the generated `rust-feature-defs.h`, so its entries become part of the global feature enum/table generation.

## Dependencies
- Consumed through macro re-expansion by `rust-feature.h` and `rust-feature.cc`.

## Integration Points
- Extends the same macro protocol (`FEATURE_ACTIVE`, etc.) used by the generated upstream-derived header.

## Risks
- Must stay synchronized with the generator contract used by `rust-feature-defs.h`.
- Local additions can diverge from the upstream Rust version pin and cause semantic mismatches.

## Test/Build Signals
- Build errors will occur if macro signatures drift.
- Feature-gating tests are the practical signal that the injected feature is recognized correctly.
