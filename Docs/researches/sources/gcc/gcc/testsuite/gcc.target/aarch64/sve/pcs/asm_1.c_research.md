# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/asm_1.c

## Purpose
This run test validates that GCC can call hand-written assembly functions that consume one SVE vector argument and return reduced scalar results. It checks the live ABI contract against hardware execution rather than only regex-matching assembly.

## Important APIs/data structures
local functions: main; ACLE entry points: svptrue_pat_b8, svdup_u8, svptrue_pat_b16, svdup_u16, svptrue_pat_b32, svdup_u32, svptrue_pat_b64, svdup_u64, svdup_s8, svdup_s16, svdup_s32, svdup_s64, and 7 more.

## Control flow
Each external callee is created with an inline `asm` definition, so GCC must honor the declared ABI without seeing a C body. The `main` function builds test vectors with `svptrue_pat_*`, duplication, or tuple constructors, calls each assembly routine, and aborts if the result is wrong. Successful execution proves both argument passing and return value recovery on real SVE hardware.

## Dependencies
headers: <arm_sve.h>; SVE ACLE intrinsics: svptrue_pat_b8, svdup_u8, svptrue_pat_b16, svdup_u16, svptrue_pat_b32, svdup_u32, svptrue_pat_b64, svdup_u64, svdup_s8, svdup_s16, and 9 more; inline assembly or inline-asm clobber lists; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support; hardware SVE support through `aarch64_sve_hw` for run-mode execution.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; the inline `asm` definitions model separately assembled callees without needing an external object file.

## Risks
Because the callee body is external assembly, GCC cannot repair a PCS mismatch at link time. Any regression in how arguments or results are classified would surface as wrong answers at runtime even though the translation unit still builds.

## Test/build signals
`dg-do`: compile; `dg-options`: -O0 -ffixed-z0 -ffixed-p0; `dg-final` blocks: 0; `check-function-bodies`: 0; `scan-assembler*`: 0; `dg-error`: 0; requires real SVE hardware support in the testsuite effective-target machinery.
