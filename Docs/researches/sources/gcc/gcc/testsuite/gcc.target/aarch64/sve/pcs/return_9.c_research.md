# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/return_9.c

## Purpose
This compile-only test validates returning `sv*x4_t` tuples and feeding all four results into follow-up computations. It is the widest tuple-return case in this batch and catches register-ordering mistakes that do not show up with smaller tuples.

## Important APIs/data structures
local functions: __attribute__; ACLE entry points: svcreate4, svdup_s8, svmla_x, svptrue_b8, svget4, svadd_x, svdup_u8, svsub_x, svdup_mf8, svtrn2, svdup_s16, svmad_x, and 15 more; attributes/macros affecting ABI: noipa.

## Control flow
Each `callee_*` constructs an `sv*x4_t` tuple with `svcreate4`. The caller feeds all four returned vectors into follow-up arithmetic, so any register-order mistake would change which vector participates in the final fused or permuting instruction sequence.

## Dependencies
headers: <arm_sve.h>; attributes: noipa; SVE ACLE intrinsics: svcreate4, svdup_s8, svmla_x, svptrue_b8, svget4, svadd_x, svdup_u8, svsub_x, svdup_mf8, svtrn2, and 17 more; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; function-body regexes are the primary oracle for prologue/epilogue or call-lowering shape.

## Risks
Multi-register tuple returns are susceptible to register-order swaps that still look type-correct to the compiler. The callers are intentionally structured so a misplaced component changes the chosen arithmetic or permutation instruction stream.

## Test/build signals
`dg-do`: compile; `dg-options`: -O -frename-registers -g; `dg-final` blocks: 1; `check-function-bodies`: 1; `scan-assembler*`: 0; `dg-error`: 0.
