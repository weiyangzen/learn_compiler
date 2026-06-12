# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-recip-sqrtf.c

## Purpose
This test checks that reciprocal-square-root estimate lowering is used across three common square-root-related loop patterns under aggressive math settings.

## Important APIs/data structures
It uses global `float[4]` arrays `a`, `b`, and `c`, declares `extern float sqrtf (float);`, and relies on the option set `-O2 -ffast-math -mrecip -mlsx -mfrecipe`. The assembly oracle is `scan-assembler-times "vfrsqrte.s" 3`.

## Control flow
There are three functions. `foo1` computes `a / sqrtf(b)`, `foo2` computes `sqrtf(a / b)`, and `foo3` computes `sqrtf(a)`. Each function loops over four elements. The test expects all three patterns to be recognized and lowered through `vfrsqrte.s`.

## Dependencies
It depends on libm-style `sqrtf` calls being visible to the optimizer, fast-math permitting reciprocal-square-root approximations, `-mfrecipe` enabling the estimate instructions, and LSX vectorization for short fixed-trip loops.

## Integration points
The file links scalar math-call recognition, reciprocal transformation, vectorizer profitability, and LSX backend support for reciprocal-square-root estimate instructions. It is broader than a single pattern test because it checks division-plus-sqrt and plain sqrt cases together.

## Risks
Counting exactly three `vfrsqrte.s` emissions assumes one transformed vectorized loop per function. Changes in inlining, loop unrolling, or refinement strategy could make the instruction count change without a real semantic regression.

## Test/build signals
Successful compilation plus exactly three `vfrsqrte.s` occurrences is the expected signal. Fewer hits suggest missed transformations; more hits may indicate duplicated or restructured lowering.
