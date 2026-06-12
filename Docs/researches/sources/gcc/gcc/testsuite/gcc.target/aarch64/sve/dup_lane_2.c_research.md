# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/dup_lane_2.c

## Purpose
Exercises lane-broadcast lowering from vector shuffle expressions. The file checks when a compile-time repeated-lane permutation can become a direct `dup` or lane move, and where out-of-range lane indices or very large vectors must avoid that fast path.

## Important APIs/data structures
Visible helpers or generated entry points include vector_size, qi_dup_h_1, qi_dup_h_31, qi_dup_s_1, qi_dup_s_15, qi_dup_d_1, qi_dup_d_7, hi_dup_s_1, hi_dup_s_15, hf_dup_s_1, hf_dup_s_11, bf_dup_s_1, bf_dup_s_13, hi_dup_d_1, and 9 more. Key macros include PERM0, PERM1, PERM2, PERM3, PERM4, PERM5, PERM6.

## Control flow
Control flow is intentionally minimal. Macros expand into many small wrappers whose only real operation is a shuffle, extract, or ACLE call, leaving the assembly directives to validate how GCC lowers each case.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives.

## Integration points
The file integrates ACLE or builtin vector operations with the AArch64 SVE backend. It is specifically checking the transition from frontend vector semantics to concrete lane, predicate, gather, or fixed-width load/store instructions.

## Risks
The usual risk is silent backend drift: a legal-looking transformation could still choose the wrong instruction form, mishandle a boundary case, or regress only for one lane width. The main hazards are off-by-one lane numbers, endianness-specific lane handling, and accidentally using `dup` for an out-of-range lane.

## Test/build signals
`dg-do`: assemble { target aarch64_asm_sve_ok }. `dg-options`: "-O -msve-vector-bits=2048 -mlittle-endian --save-temps". `dg-final` checks: 1 directive(s), including { dg-final { check-function-bodies "**" "" } }. The file is primarily compile/assemble-time and validates backend output through assembler regexes or `check-function-bodies` patterns.
