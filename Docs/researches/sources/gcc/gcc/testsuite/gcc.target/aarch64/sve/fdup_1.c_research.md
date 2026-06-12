# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/fdup_1.c

## Purpose
Exercises floating-point immediate splat recognition. The loops assign a single FP constant to large arrays and verify which values can use SVE `fmov` immediate encodings, which values should use zero moves, and which values must be synthesized without miscompilation.

## Important APIs/data structures
Key macros include NUM_ELEMS, DEF_SET_IMM, DEF_SET_IMM_FP. Header dependencies visible in the file are <stdint.h>. Important instruction mnemonics referenced by the checks are fmov, mov.

## Control flow
The file's executable logic is small and test-oriented: 1 `for` loop(s), assembler scan directives that count or forbid key instructions. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <stdint.h>. `stdint.h` supplies fixed-width element types so lane sizes are explicit.

## Integration points
These checks sit at the boundary between generic GCC optimizations and the AArch64 backend. They start from ordinary C loops or vector constructors, then verify that constant folding, vectorization, and final instruction selection agree on a compact SVE or Neon lowering.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. Immediate FP encoding support is sparse, so it is easy for the backend either to miss a legal `fmov` case or to try an illegal one.

## Test/build signals
`dg-do`: assemble { target aarch64_asm_sve_ok }. `dg-options`: "-O3 -fno-tree-loop-distribute-patterns --save-temps". `dg-final` checks: 17 directive(s), including { dg-final { scan-assembler-times {\tfmov\tz[0-9]+\.s,} 7 } }, { dg-final { scan-assembler-times {\tfmov\tz[0-9]+\.s, #1.0e\+0\n} 1 } }, { dg-final { scan-assembler-times {\tfmov\tz[0-9]+\.s, #1.0625e\+0\n} 1 } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
