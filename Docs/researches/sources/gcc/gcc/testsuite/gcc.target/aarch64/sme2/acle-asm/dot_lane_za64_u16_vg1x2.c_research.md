# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/dot_lane_za64_u16_vg1x2.c

## Purpose
This file validates lane-based ZA dot-product intrinsics such as `svdot_lane_za64_u16_vg1x2`, `svdot_lane_za64_vg1x2`, checking that they lower to `udot` against the correct ZA element width and `vgx` tuple shape.

## Important APIs/Data Structures
- Macro harness: `TEST_ZA_LANE`, `TEST_ZA_LANE_Z15`.
- ACLE intrinsics exercised: `svdot_lane_za64_u16_vg1x2`, `svdot_lane_za64_vg1x2`.
- Key vector/scalar types visible in the file: `svuint16x2_t`, `svuint16_t`.
- Expected AArch64 instruction forms: `udot`.

## Control Flow
Every `TEST_ZA_LANE` or `TEST_ZA_LANE_Z15` expansion is linear: establish any required slice arithmetic or `fpmr` state, issue one ZA lane dot-product, then return. The scenarios deliberately vary slice values (`0`, `w0`, `w8`, `w8 + 7`, `w8 + 8`, `w0 - 1`), lane immediates, and awkward source registers so that register shuffles and spills become part of the checked assembly contract.

## Dependencies
- `#include "test_sme2_acle.h"` supplies the local test macros used to materialize the wrapper functions and expose them to the testsuite harness.
- DejaGNU directives in the file: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- Target tuning inside the source: `#pragma GCC target "+sme-i16i64"`.

## Integration Points
- The file integrates with the GCC AArch64 testsuite through `check-function-bodies`, so its contract is the emitted assembly text rather than runtime output.
- It exercises the ACLE-to-backend mapping path: typed intrinsics and overloaded spellings are expected to converge on the same instruction selection.
- ZA forms also touch SME streaming-state code generation, including slice addressing and tuple-shape selection (`vgx2`/`vgx4`).

## Risks
- Coverage explicitly checks lane immediates at the edges used by the intrinsic family and verifies tuple-width selection through `vgx2` or `vgx4`.
- Files that use FP8 also validate `msr fpmr` setup before the arithmetic instruction.
- `z15` spill/restore and `z16` remap cases catch allocator interactions that could silently change the checked instruction form.
- Slice arithmetic and tuple grouping are encoded in the instruction spelling; a backend change can preserve semantics while targeting the wrong `vgx` shape or ZA element width.

## Test/Build Signals
- Build gating present in-file: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- The file emits 10 checked wrapper functions through `TEST_ZA_LANE`, `TEST_ZA_LANE_Z15`.
- Primary assembly mnemonics under test: `udot`.
- Scenario coverage spans constant and register slices, slice offsets around the encoding boundary, lane immediates, `z15` spill/restore, and high-register remaps.
