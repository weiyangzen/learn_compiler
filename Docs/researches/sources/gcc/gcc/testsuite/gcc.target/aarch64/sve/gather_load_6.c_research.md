# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/gather_load_6.c

## Purpose
Exercises vectorized gather loads from indexed loops. The family spans signed and unsigned indices, 32-bit and 64-bit addressing, OpenMP SIMD cases, and scalarized edge cases so GCC has to pick the right `ld1*` gather addressing mode instead of emitting unnecessary shifts, extends, or scalar extractions.

## Important APIs/data structures
Key macros include INDEX16, INDEX32, TEST_LOOP, TEST_ALL. Header dependencies visible in the file are <stdint.h>. Important instruction mnemonics referenced by the checks are sunpkhi, sunpklo, ld1w, ld1d.

## Control flow
The file's executable logic is small and test-oriented: 1 `for` loop(s), assembler scan directives that count or forbid key instructions. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <stdint.h>. `stdint.h` supplies fixed-width element types so lane sizes are explicit.

## Integration points
The test integrates the loop vectorizer with AArch64-specific instruction selection. A small scalar loop is expected to be recognized as a higher-level vector idiom and then matched onto one of the SVE arithmetic, gather, conversion, or rounding instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. Addressing-mode choice, earlyclobber register allocation, and redundant sign/zero extension are the main backend hazards.

## Test/build signals
`dg-do`: assemble { target aarch64_asm_sve_ok }. `dg-options`: "-O2 -ftree-vectorize -fwrapv --save-temps --param aarch64-vect-compare-costs=0". `dg-final` checks: 6 directive(s), including { dg-final { scan-assembler-times {\tsunpkhi\tz[0-9]+\.s, z[0-9]+\.h\n} 3 } }, { dg-final { scan-assembler-times {\tsunpklo\tz[0-9]+\.s, z[0-9]+\.h\n} 3 } }, { dg-final { scan-assembler-times {\tsunpkhi\tz[0-9]+\.d, z[0-9]+\.s\n} 3 } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
