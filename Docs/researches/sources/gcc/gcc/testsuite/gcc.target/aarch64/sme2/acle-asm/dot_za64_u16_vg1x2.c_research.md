# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/dot_za64_u16_vg1x2.c

## Purpose
This file validates full-tuple ZA dot-product intrinsics such as `svdot_za64_u16_vg1x2`, `svdot_za64_vg1x2` and the embedded `_single` forms, ensuring GCC lowers them to `udot` with the correct ZA shape and tuple grouping.

## Important APIs/Data Structures
- Macro harness: `TEST_ZA_XN`, `TEST_ZA_SINGLE`, `TEST_ZA_SINGLE_Z15`.
- ACLE intrinsics exercised: `svdot_za64_u16_vg1x2`, `svdot_za64_vg1x2`, `svdot_single_za64_u16_vg1x2`.
- Key vector/scalar types visible in the file: `svuint16x2_t`, `svuint16_t`.
- Expected AArch64 instruction forms: `udot`.

## Control Flow
Control flow is intentionally flat. `TEST_ZA_XN` blocks create one full-tuple dot-product per function, while files that also contain `TEST_ZA_SINGLE` add a second sweep over the scalar-source form. The checked cases move through constant and register slice selectors, offset slices, aligned and awkward tuple registers, and explicit assembler-only misalignment scenarios that are left for the assembler to diagnose.

## Dependencies
- `#include "test_sme2_acle.h"` supplies the local test macros used to materialize the wrapper functions and expose them to the testsuite harness.
- DejaGNU directives in the file: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- Target tuning inside the source: `#pragma GCC target "+sme-i16i64"`.

## Integration Points
- The file integrates with the GCC AArch64 testsuite through `check-function-bodies`, so its contract is the emitted assembly text rather than runtime output.
- It exercises the ACLE-to-backend mapping path: typed intrinsics and overloaded spellings are expected to converge on the same instruction selection.
- ZA forms also touch SME streaming-state code generation, including slice addressing and tuple-shape selection (`vgx2`/`vgx4`).

## Risks
- The files are sensitive to tuple grouping (`vgx2` versus `vgx4`) and to whether source registers can be consumed directly or require move sequences.
- FP8-based tests additionally require `fpmr` setup, so regressions can appear either in arithmetic selection or in control-register sequencing.
- Where comments say the assembler should check misalignment, the test intentionally allows broader assembly text there; that makes these files weaker at pinning down exact move sequences in those specific cases.
- Slice arithmetic and tuple grouping are encoded in the instruction spelling; a backend change can preserve semantics while targeting the wrong `vgx` shape or ZA element width.
- Misaligned-register cases intentionally leave details to the assembler, so those specific scenarios are less precise than the fully pinned patterns.

## Test/Build Signals
- Build gating present in-file: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- The file emits 25 checked wrapper functions through `TEST_ZA_XN`, `TEST_ZA_SINGLE`, `TEST_ZA_SINGLE_Z15`.
- Primary assembly mnemonics under test: `udot`.
- Scenario coverage spans aligned tuples, misaligned assembler-only cases, slice arithmetic, high-register tuples, plus embedded `_single` coverage and ZA shape selection.
