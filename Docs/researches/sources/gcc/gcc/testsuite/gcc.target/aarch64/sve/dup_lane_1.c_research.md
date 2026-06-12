# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/dup_lane_1.c

## Purpose
Exercises lane-broadcast lowering from vector shuffle expressions. The file checks when a compile-time repeated-lane permutation can become a direct `dup` or lane move, and where out-of-range lane indices or very large vectors must avoid that fast path.

## Important APIs/data structures
Visible helpers or generated entry points include vector_size. Key macros include MASK_2, MASK_4, MASK_8, MASK_16, MASK_32, INDEX_4, INDEX_8, INDEX_16, INDEX_32, DUP_LANE, TEST_ALL. Header dependencies visible in the file are <stdint.h>. Important instruction mnemonics referenced by the checks are tbl, mov, dup.

## Control flow
Control flow is intentionally minimal. Macros expand into many small wrappers whose only real operation is a shuffle, extract, or ACLE call, leaving the assembly directives to validate how GCC lowers each case.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <stdint.h>. `stdint.h` supplies fixed-width element types so lane sizes are explicit.

## Integration points
The file integrates ACLE or builtin vector operations with the AArch64 SVE backend. It is specifically checking the transition from frontend vector semantics to concrete lane, predicate, gather, or fixed-width load/store instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. The main hazards are off-by-one lane numbers, endianness-specific lane handling, and accidentally using `dup` for an out-of-range lane.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O -msve-vector-bits=256". `dg-final` checks: 17 directive(s), including { dg-final { scan-assembler-not {\ttbl\t} } }, { dg-final { scan-assembler-times {\tmov\tz[0-9]+\.d, d[0-9]} 2 { target aarch64_little_endian } } }, { dg-final { scan-assembler-times {\tdup\tz[0-9]+\.d, z[0-9]+\.d\[0\]} 2 { target aarch64_big_endian } } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
