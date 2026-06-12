# Research: sources/gcc/gcc/rust/util/rust-intrinsic-values.h

## Purpose
This header centralizes string constants for Rust intrinsic names recognized by the frontend.

## Important APIs/data structures
- `Rust::Values::Intrinsics` constants include low-level operations such as `ABORT`, `OFFSET`, `TRANSMUTE`, overflow ops, atomic loads/stores, unchecked arithmetic, rotation/wrapping/saturating operations, `LIKELY`, `UNLIKELY`, `TYPE_NAME`, `BLACK_BOX`, and many others.

## Control flow
- There is no runtime control flow; this is a compile-time constant namespace encoded as a class.

## Dependencies
- No includes are needed.

## Integration points
- Shared by intrinsic recognition and lowering logic so code can compare against named constants instead of raw string literals.
- The breadth of the list shows its relevance to code generation, const evaluation, and builtins support.

## Risks
- The list is hand-curated and can become stale as Rust adds or removes intrinsics.
- Presence in this table does not imply implementation exists elsewhere; consumers still need actual lowering support.

## Test/build signals
- No executable tests are included.
- Consistency is validated indirectly when intrinsic dispatch code compiles and runtime/frontend tests cover supported intrinsic names.
