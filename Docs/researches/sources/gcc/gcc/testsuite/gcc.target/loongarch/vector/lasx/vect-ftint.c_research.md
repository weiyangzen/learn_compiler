# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-ftint.c

## Purpose
This compile-only test validates conversion of floating-point builtins to integer results, checking both LSX and LASX instruction selection for ceil, floor, nearbyint, rint, round, roundeven, and trunc.

## Important APIs/Data Structures
- Output arrays `out_x` and `out_y` hold integer and long results.
- Input arrays `x` and `y` supply `float` and `double` data.
- Macro `TEST(op, N, func)` emits the conversion loops.

## Control Flow
- Each generated function walks a fixed-size array and assigns `out_*[i] = __builtin_func(op[i])`.
- The compiler is expected to vectorize or otherwise lower the loop to the appropriate float-to-int conversion instructions when semantics allow.

## Dependencies
- LASX plus math-builtin lowering flags.
- `-O2 -mabi=lp64d -mdouble-float -fno-math-errno -ffp-int-builtin-inexact -mlasx -mcmodel=normal`.

## Integration Points
- Mirrors `vect-frint.c` but targets FP-to-integer conversions rather than FP-to-FP rounding.
- Baseline for the no-inexact variant.

## Risks
- Conversion semantics are exception-sensitive, making the exact expectations somewhat policy-dependent.
- Compile-only verification cannot directly confirm runtime exceptions or corner-value saturation behavior.

## Test/Build Signals
- Positive scans for `vftintrp/m/ne`, `xvftintrp/m/ne`, and allowed `vftint`/`xvftint` instructions.
- `nearbyint` remains a PLT call, and `round` falls back to the library.
- Negative scans ensure `trunc` does not use PLT calls in this baseline configuration.
