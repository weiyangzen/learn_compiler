# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/builtin-frexp-1.c

## Purpose
Verifies constant folding of `frexp` across normal values, signed zeros, infinities, and NaNs, while also checking exponent outputs and side-effect preservation in the pointer argument.

## Important APIs/Data Structures
`CKSGN_*` compares sign bits, `CKEXP` conditionally checks exponent propagation when optimization is enabled, `TESTIT_FREXP` validates mantissa/exponent pairs for specific inputs, and `TESTIT_FREXP2` covers infinities/NaNs plus side effects in the exponent-pointer expression. `bar(int)` is a `noipa` helper used to keep the exponent result observable.

## Control Flow
`foo` enumerates many exact `frexp` decompositions for powers of two, fractions, and signed zeros, then checks infinite and NaN inputs through `TESTIT_FREXP2`. `main` calls `foo`, so this is a genuine runtime test, although some exponent checks only activate under optimization.

## Dependencies
The file depends on `__builtin_frexp*`, `__builtin_isinf*`, `__builtin_isnan*`, `__builtin_copysign*`, and `__builtin_abort`. DejaGnu requires infinity support and adds target-specific FP options where needed.

## Integration Points
This bridges constant folding with runtime-observable side effects for `frexp`. It is useful for catching mis-folds that lose sign, compute the wrong exponent, or skip evaluation of the pointer argument.

## Risks
The exponent checks are weaker without optimization because `CKEXP` becomes a no-op. Special-value handling is also inherently sensitive to target FP format and option-controlled algebraic simplifications.

## Test/Build Signals
`dg-do link` means the nominal harness is link-only, but the source contains runtime aborts in helper checks, so the file doubles as an executable semantic oracle. Target-specific options indicate known dependencies on infinity support and composite FP formats.
