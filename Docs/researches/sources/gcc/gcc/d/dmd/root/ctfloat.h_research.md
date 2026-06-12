# Research: sources/gcc/gcc/d/dmd/root/ctfloat.h

## Purpose
Declares the compile-time floating-point helper layer used by the front-end for parsing, formatting, hashing, classification, and math on `real_t`.

## Important APIs/data structures
`real_t` aliases `longdouble`. `CTFloat` exposes transcendental functions, rounding/log/exp helpers, min/max/copysign/fma, classification helpers (`isNaN`, `isSNaN`, `isInfinity`, `isIdentical`), parsing/printing (`parse`, `sprint`), `hash`, canonical constants (`zero`, `one`, `minusone`, `half`), and `initialize`.

## Control flow
Compiler startup initializes the canonical constants. Parsing and constant folding then call `parse` and the math helpers, while diagnostics/pretty-printers use `sprint`. Hashing and identity helpers support value interning/comparison logic.

## Dependencies
Depends on `dcompat.h` and `longdouble.h`.

## Integration points
Used by `globals.h` for compiler-wide floating types, `complex_t.h` for complex arithmetic, and constant expression handling throughout semantic analysis and lowering.

## Risks
Compile-time floating behavior must stay stable across hosts, but `longdouble` is platform-sensitive. Any mismatch between `CTFloat` semantics and backend/runtime expectations can cause constant-folding drift.

## Test/build signals
Signals include deterministic parsing/printing, correct classification of NaN/infinity, and consistent constant-folded floating results across targets.
