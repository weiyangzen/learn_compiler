# Research: sources/gcc/libgcc/udivmodhi4.c

## Purpose
Implements the actual 16-bit unsigned divide/modulo core used by `__udivhi3` and `__umodhi3`. It computes either quotient or remainder from the same shift-subtract loop depending on the `modwanted` flag.

## Important APIs/data structures
Exports `unsigned short __udivmodhi4(unsigned short num, unsigned short den, int modwanted)`. Important locals are the current alignment bit `bit` and the accumulating quotient `res`.

## Control flow
The algorithm starts with `bit = 1` and left-shifts both `den` and `bit` until the denominator is aligned near the numerator, the high bit would be set, or `bit` would wrap out. It then walks the alignment back down: if `num >= den`, it subtracts the current denominator and ORs the current bit into the quotient. After shifting both `bit` and `den` right one step at a time, it returns either the final remainder `num` or the built quotient `res`.

## Dependencies
The file is self-contained and does not include headers. It relies only on the width and shift behavior of `unsigned short` and on the literal high-bit mask `(1U << 15)` matching the intended 16-bit operation width.

## Integration points
This is the arithmetic engine behind the wrapper symbols in `udivhi3.c`. Compiler-generated code that calls those wrappers ultimately lands in this function for the actual computation.

## Risks
There is no explicit divide-by-zero guard. If `den` is zero, the alignment loop terminates only when `bit` shifts out, and the routine then returns `0` for quotient mode or the original numerator for remainder mode, which is not a checked error path. The hard-coded top-bit mask also assumes a 16-bit `unsigned short` ABI.

## Test/build signals
The fixed `(1U << 15)` mask is the clearest build signal that this source is specialized for HI-mode width rather than being generic. There are no local assertions, so width mismatches would surface only through target build configuration or runtime tests.
