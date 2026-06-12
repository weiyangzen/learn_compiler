# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/nosve_3.c

## Purpose
This negative compile test verifies that SVE PCS use is rejected when the function is compiled under `#pragma GCC target "+nosve"`. Each file isolates a different illegal declaration or call site so the diagnostic surface stays precise.

## Important APIs/data structures
local functions: f; ACLE entry points: svbool_t.

## Control flow
Each file is intentionally tiny: a declaration under `+nosve`, one operation that uses an SVE type or SVE-typed function, and an attached `dg-error` marker. There is no runtime path; success means GCC stops compilation at the annotated use site with the expected class of error.

## Dependencies
headers: <arm_sve.h>; SVE ACLE intrinsics: svbool_t; the GCC testsuite dg harness and `check-function-bodies` / `scan-assembler` support.

## Integration points
The file integrates with the AArch64 SVE PCS testsuite under `gcc.target/aarch64/sve/pcs`; it is consumed by the DejaGnu dg driver rather than by user-facing build rules; the `dg-error` markers integrate directly with front-end diagnostic matching.

## Risks
If the diagnostics weaken, non-SVE code could accidentally declare or call SVE-typed interfaces and only fail later at assembly or link time. The files therefore guard not just correctness but also the quality and location of the front-end errors.

## Test/build signals
`dg-do`: compile; `dg-options`: none; `dg-final` blocks: 0; `check-function-bodies`: 0; `scan-assembler*`: 0; `dg-error`: 1.
