# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/args_7.c

## Purpose
This compile-only test verifies that a late `svint8_t` argument is passed on the stack after many general-purpose, predicate, and tuple arguments have already consumed the normal PCS registers. The test is focused on the caller-side store and callee-side reload path.

## Important APIs/data structures
local functions: __attribute__; ACLE entry points: svst1, svdup_s8; attributes/macros affecting ABI: noipa.

## Control flow
A small `caller` passes a constant duplicated SVE value after enough earlier arguments to force stack passing. The `callee` performs a single `svst1`, so the whole test reduces to whether the compiler placed the stacked argument where the callee reloads it. The body-matching comments and `scan-assembler` regexes pin down the exact stack slot and base register.

## Dependencies
headers: <arm_sve.h>; attributes: noipa; SVE ACLE intrinsics: svst1, svdup_s8; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; function-body regexes are the primary oracle for prologue/epilogue or call-lowering shape; extra assembler regexes pin down specific instructions, offsets, or absences.

## Risks
The main risk is silent ABI drift: a wrong stack offset, tuple-lane reversal, or predicate-width mismatch could still compile cleanly but break interoperation with separately compiled code or assembly. The default-endian variants exist because lane packing and spill/reload sequences are especially easy to get wrong there.

## Test/build signals
`dg-do`: compile; `dg-options`: -O -g; `dg-final` blocks: 2; `check-function-bodies`: 1; `scan-assembler*`: 1; `dg-error`: 0.
