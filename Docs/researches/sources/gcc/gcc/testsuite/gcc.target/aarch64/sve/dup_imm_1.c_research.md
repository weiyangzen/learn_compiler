# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/dup_imm_1.c

## Purpose
Exercises constant splat recognition for integer loops. The helpers assign one immediate value across a full array, and the test checks whether GCC selects SVE `mov`/`dup` encodings for valid immediates and falls back safely for unsupported constants without asserting internally.

## Important APIs/data structures
Key macros include NUM_ELEMS, DEF_SET_IMM. Header dependencies visible in the file are <stdint.h>. Important instruction mnemonics referenced by the checks are mov.

## Control flow
The file's executable logic is small and test-oriented: 1 `for` loop(s), assembler scan directives that count or forbid key instructions. Most behavior comes from macro expansion or from how the vectorizer/ACLE lowering transforms a straight-line helper function.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <stdint.h>. `stdint.h` supplies fixed-width element types so lane sizes are explicit.

## Integration points
These checks sit at the boundary between generic GCC optimizations and the AArch64 backend. They start from ordinary C loops or vector constructors, then verify that constant folding, vectorization, and final instruction selection agree on a compact SVE or Neon lowering.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. This family is especially sensitive to immediate encoding boundaries such as signed byte/halfword limits and repeated-byte patterns that should be recognized as splats.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O3 -fno-tree-loop-distribute-patterns". `dg-final` checks: 29 directive(s), including { dg-final { scan-assembler {\tmov\tz[0-9]+\.b, #-1\n} } }, { dg-final { scan-assembler {\tmov(?:i\td|\tz)([0-9]+)(?:\.[bhsd])?, #0\n} } }, { dg-final { scan-assembler {\tmov\tz[0-9]+\.b, #1\n} } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
