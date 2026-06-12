# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/saves_1_le_nowrap.c

## Purpose
This compile-only save/restore test checks callee-side preservation of the AArch64 SVE callee-saved z and p registers with shrink-wrap disabled and little-endian code generation. The individual `test_*` functions cover full clobber sets, partial clobber sets, and narrow cases that should save only one predicate or one vector register.

## Important APIs/data structures
local functions: test_1, test_2, test_3, test_4, test_5, test_6, test_7; ACLE entry points: svptrue_b8, svdup_s8.

## Control flow
The file is a suite of small functions (test_1, test_2, test_3, test_4, test_5, test_6, test_7) that each clobber a chosen set of z/p registers with inline asm and then perform a simple SVE operation or return value. GCC must insert the prologue saves before the clobber, reload after the clobber, and avoid saving registers that the specific test does not require. The body comments are the real oracle: they spell out the exact `addvl`, `str`, `ldr`, `st1d`, and `ld1d` sequence expected for each case.

## Dependencies
target pragma: arm_sve.h; SVE ACLE intrinsics: svptrue_b8, svdup_s8; inline assembly or inline-asm clobber lists; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; function-body regexes are the primary oracle for prologue/epilogue or call-lowering shape.

## Risks
The risky area is prologue/epilogue generation around callee-saved SVE state, especially with shrink-wrap disabled. Bugs here can either waste stack space by over-saving or, worse, lose live z/p state across the function or nested calls.

## Test/build signals
`dg-do`: compile; `dg-options`: -O -mlittle-endian -fno-shrink-wrap -fno-stack-clash-protection -g; `dg-final` blocks: 1; `check-function-bodies`: 1; `scan-assembler*`: 0; `dg-error`: 0.
