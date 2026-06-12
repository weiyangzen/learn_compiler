# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/cnot_u64.c

## Purpose
This file verifies that AArch64 SVE ACLE conditional bitwise NOT intrinsics for unsigned 64-bit lanes lower to `cnot` across merge, zeroing, and passthrough forms, including the register-prefix sequences needed when the result is not already tied to the source.

## Important APIs/data structures
Macro harnesses: `TEST_UNIFORM_Z`.
ACLE entry points: `svcnot_u64_m`, `svcnot_m`, `svcnot_u64_z`, `svcnot_z`, `svcnot_u64_x`, `svcnot_x`.
Type surface: `svuint64_t`.

## Control flow
Each wrapper is a single intrinsic call, so the only meaningful control-flow variation is the requested SVE form. The source order moves through merge (`_m`), zeroing (`_z`), and passthrough (`_x`) variants while alternating tied and untied destinations to expose when `movprfx` is required.

## Dependencies
The file includes `test_sve_acle.h`, which supplies the local `TEST_*` wrapper macros and the surrounding ACLE test scaffolding. Its `dg-final` `check-function-bodies` directive with `-DCHECK_ASM` ties the file into the GCC DejaGnu compile-and-scan pipeline rather than any runtime execution path.

## Integration points
This file connects the ACLE merge, zeroing, and passthrough APIs to the backend `cnot` instruction form and to the register-prefix handling needed for destructive predicated operations.

## Risks
The main risk is incorrect `movprfx` insertion or omission, which would change inactive-lane semantics between merge, zeroing, and passthrough forms.

## Test/build signals
Expected assembly signals include `cnot`, `mov`, `movprfx` plus a trailing `ret` in every wrapper. `movprfx` should only appear in the untied or zeroing setups called out by the regex comments.
