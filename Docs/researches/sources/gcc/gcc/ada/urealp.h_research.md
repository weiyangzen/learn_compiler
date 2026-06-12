# Research: sources/gcc/gcc/ada/urealp.h

## Purpose
This header exposes GNAT universal-real helpers to C/C++ code, mainly for inspecting rational components and performing machine-rounding conversion through Ada runtime/frontend logic.

## Important APIs/data structures
- Accessors include `Numerator`, `Denominator`, `Rbase`, `Norm_Den`, `Norm_Num`, `UR_Is_Negative`, and `UR_Is_Zero`.
- `enum Rounding_Mode` defines `Floor`, `Ceiling`, `Round`, and `Round_Even`.
- `Machine` converts a `Ureal` to machine form for a target entity and location context.

## Control flow
- The header only declares APIs; real control flow exists in the linked Ada/C implementation.
- The surface implies a decomposition model where universal reals are stored as normalized rational components plus a base/exponent interpretation.

## Dependencies
- Depends on GNAT types `Uint`, `Ureal`, `Nat`, `Boolean`, `Entity_Id`, and `Node_Id`.
- Uses `extern "C"` for C++ consumers.

## Integration points
- Used by Ada frontend helpers that must reason about compile-time real values while interacting with GCC-side code.
- `Machine` links this numeric layer to entity semantics and diagnostic/source context.

## Risks
- As with other manually mirrored headers, synchronization with Ada `Urealp` is mandatory.
- The interface is thin and unchecked; invalid `Ureal` handles will fail in downstream implementations rather than here.

## Test/build signals
- Header-only contract; build confidence comes from successful integration with real-constant folding and target conversion logic in the Ada frontend.
