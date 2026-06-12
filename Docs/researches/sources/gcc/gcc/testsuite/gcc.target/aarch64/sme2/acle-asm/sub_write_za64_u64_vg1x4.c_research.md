# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/sub_write_za64_u64_vg1x4.c

## Purpose
This file validates the SME2 subtract-with-writeback ACLE entry points for `svuint64x4_t` ZA slices in `vg1x4` mode. It checks both the full tuple-pair form and the single-vector writeback form, ensuring GCC emits `sub za.d` updates for the correct row selector, tuple span, and source register grouping.

## Important APIs/Data Structures
- Macro harness: `TEST_ZA_XN`, `TEST_ZA_SINGLE`, `TEST_ZA_SINGLE_Z15`.
- Core intrinsics: `svsub_write_za64_u64_vg1x4`, `svsub_write_za64_vg1x4`, `svsub_write_single_za64_u64_vg1x4`.
- Data structures: `svuint64x4_t`, `svuint64_t`.
- The file exercises both strongly typed intrinsics and the overloaded `svsub_write_za*_vg1x*` aliases from the shared header.

## Control Flow
The first block of wrappers uses `TEST_ZA_XN` to cover row-selection materialization from immediate zero, incoming W registers, direct `w8`/`w11` selectors, and arithmetic selectors such as `+7`, `+8`, and `-1`. It then checks aligned and intentionally awkward tuple starts so the assembler/backend jointly validate grouping rules. The second block uses `TEST_ZA_SINGLE` to test the single-vector writeback form, including special cases that spill `z15` around the call site or move `z16` into a lower temporary. Across `17 wrappers, the file makes sure tuple-width-specific register spans stay intact while the row selector is normalized into the SME2 `za` addressing format.

## Dependencies
The source depends on `test_sme2_acle.h` for macro expansion and ACLE declarations. It also enables `+sme-i16i64` because 64-bit ZA slice forms require that feature subset. No runtime library is involved; the dependency is entirely on frontend declarations and backend assembler support.

## Integration Points
The integration surface is the lowering path from ACLE tuple abstractions to concrete ZA row updates. These tests are especially useful for catching regressions in overloaded intrinsic resolution, tuple grouping validation, and the backend rules that distinguish tuple-pair and single-vector writeback encodings.

## Risks
The most brittle cases are the intentionally misaligned Z-register starts and the explicit `z15`/`z16` preservation patterns. Backend changes that use different scratch registers or fold row arithmetic differently can invalidate the regex. Signed and unsigned variants share the same instruction shape, so type-resolution bugs are another realistic failure mode even when assembly still looks plausible.

## Test/Build Signals
The build signal is the top-level `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */` check. The file is compile-only; a pass means the expected `sub za` form and register choreography survived instruction selection for this specific element width and tuple span.
