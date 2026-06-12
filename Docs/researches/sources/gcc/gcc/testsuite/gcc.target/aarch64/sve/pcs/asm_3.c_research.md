# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/asm_3.c

## Purpose
This run test validates calls into hand-written assembly that consume SVE tuple arguments and return a single SVE vector result. It checks that tuple packing and result unpacking remain ABI-compatible with external assembly.

## Important APIs/data structures
local functions: main; ACLE entry points: svptest_any, svptrue_b8, svcmpne, svcreate2.

## Control flow
Each external callee is created with an inline `asm` definition, so GCC must honor the declared ABI without seeing a C body. The `main` function builds test vectors with `svptrue_pat_*`, duplication, or tuple constructors, calls each assembly routine, and aborts if the result is wrong. Successful execution proves both argument passing and return value recovery on real SVE hardware.

## Dependencies
headers: <arm_sve.h>; SVE ACLE intrinsics: svptest_any, svptrue_b8, svcmpne, svcreate2; inline assembly or inline-asm clobber lists; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support; hardware SVE support through `aarch64_sve_hw` for run-mode execution.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; the inline `asm` definitions model separately assembled callees without needing an external object file.

## Risks
Because the callee body is external assembly, GCC cannot repair a PCS mismatch at link time. Any regression in how arguments or results are classified would surface as wrong answers at runtime even though the translation unit still builds.

## Test/build signals
`dg-do`: compile; `dg-options`: -O0 -ffixed-z0 -ffixed-p0; `dg-final` blocks: 0; `check-function-bodies`: 0; `scan-assembler*`: 0; `dg-error`: 0; requires real SVE hardware support in the testsuite effective-target machinery.
