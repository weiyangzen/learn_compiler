# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ld4q_bf16.c

## Purpose
This file verifies tuple load lowering for `svld4q_bf16` and overloaded `svld4q` on AArch64 SVE2.1. It expects `ld4q	{z0\.q - z3\.q}, p0/z, \[x0\]` for `svbfloat16x4_t`, using `31` `TEST_LOAD` cases to cover base, scaled register indexing, VL-relative displacements, mirrored `_vnum` entry points, and tuple-specific dynamic indexing.

## Important APIs/Data Structures
- APIs under test: `svld4q_bf16`, `svld4q`, `svld4q_vnum_bf16`, and `svld4q_vnum`.
- Data shapes: `svbfloat16x4_t` tuple results over `bfloat16_t` elements, `p0` predicate gating, and `x0`/`x1` address operands synthesized by `TEST_LOAD`.
- Address cases present in the file: register index multipliers `1, 2, 4, 8`; VL-scaled forward labels `1, 2, 3, 4, 28, 32`; VL-scaled backward labels `-1, -2, -3, -4, -32, -36`; vnum forward labels `0, 1, 2, 3, 4, 28, 32`, vnum backward labels `-1, -2, -3, -4, -32, -36`, a dynamic `x1` vnum path.

## Control Flow
Control flow is linear and macro-driven. Each expected assembly comment is paired with one `TEST_LOAD` instantiation, so the file builds a bank of one-function probes that differ only in addressing expression and in whether they call the typed or overloaded intrinsic spelling.

## Dependencies
- `test_sve_acle.h` supplies the `TEST_LOAD` macro, the ACLE declarations, and the body-check glue used by the testsuite.
- `#pragma GCC target "+sve2p1"` and the top-level `dg-do` directives tie the file to AArch64 assemblers and compilers that understand SVE2.1 tuple-load syntax.
- The file also depends on DejaGNU support for `check-function-bodies` so the embedded regex comments become executable expectations.

## Integration Points
- Front-end integration: typed intrinsics and overloaded aliases must resolve to the same builtin family for this element type.
- Middle/back-end integration: GCC has to preserve the intended address expression long enough for the AArch64 expander and address combiner to choose the expected SVE load form.
- Testsuite integration: the function-body checker consumes the nearby regex comments, so comment text and generated symbol names are coupled.

## Risks
These tuple-width tests are intentionally a bit permissive for some hard-to-encode addresses. Dynamic `x1` vnum cases allow more than one legal sequence, and the largest positive/negative displacements often accept precomputed register addresses rather than a single exact instruction shape. The dynamic `x1` vnum case explicitly accepts either a fused `cntb`/`madd` address or a separate `mul` plus indexed load sequence.

## Test/Build Signals
- `dg-do assemble` runs when `aarch64_asm_sve2p1_ok` is available; otherwise the file still requires a successful compile path.
- `dg-skip-if` excludes `-DSTREAMING_COMPATIBLE`, so the report should not treat this as a streaming-mode coverage test.
- `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }` means the decisive signal is assembly text matching, not runtime execution or linker output.
