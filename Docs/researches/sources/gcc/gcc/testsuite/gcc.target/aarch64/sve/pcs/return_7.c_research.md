# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/return_7.c

## Purpose
This compile-only test validates returning `sv*x2_t` tuples in z-register pairs and then destructuring them with `svget2`. The caller-side arithmetic checks that each tuple lane arrives in the expected register position.

## Important APIs/data structures
local functions: __attribute__; ACLE entry points: svcreate2, svdup_s8, svtrn1, svget2, svdup_u8, svtrn2, svdup_mf8, svdup_s16, svdup_u16, svdup_f16, svzip1, svdup_bf16, and 7 more; attributes/macros affecting ABI: noipa.

## Control flow
Each `callee_*` constructs an `sv*x2_t` tuple with `svcreate2`. The matching `caller_*` retrieves both members with `svget2` and combines them with `svtrn*` or `svzip*`, which makes tuple-register ordering visible in the generated assembly.

## Dependencies
headers: <arm_sve.h>; attributes: noipa; SVE ACLE intrinsics: svcreate2, svdup_s8, svtrn1, svget2, svdup_u8, svtrn2, svdup_mf8, svdup_s16, svdup_u16, svdup_f16, and 9 more; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; function-body regexes are the primary oracle for prologue/epilogue or call-lowering shape.

## Risks
Multi-register tuple returns are susceptible to register-order swaps that still look type-correct to the compiler. The callers are intentionally structured so a misplaced component changes the chosen arithmetic or permutation instruction stream.

## Test/build signals
`dg-do`: compile; `dg-options`: -O -g; `dg-final` blocks: 1; `check-function-bodies`: 1; `scan-assembler*`: 0; `dg-error`: 0.
