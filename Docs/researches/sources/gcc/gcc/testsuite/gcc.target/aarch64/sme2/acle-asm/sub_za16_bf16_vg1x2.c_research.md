# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/sub_za16_bf16_vg1x2.c

## Purpose
This file is a unary ZA-accumulator subtraction test for `svbfloat16x2_t` in `vg1x2` mode. Its role is to prove that the typed ACLE intrinsic and the overloaded `svsub_za*` alias lower to `bfsub` with the correct ZA row selector and tuple register span for this data domain.

## Important APIs/Data Structures
- Macro harness: `TEST_ZA_XN`.
- Core intrinsics: `svsub_za16_bf16_vg1x2`, `svsub_za16_vg1x2`.
- Data structures: `svbfloat16x2_t`.
- The only callable surface here is the one-source ZA update form; there are no writeback-single or lane variants in this file.

## Control Flow
Every wrapper is emitted through `TEST_ZA_XN`. The sequence starts with literal-zero and incoming-register row selectors, then moves through direct `w8`/`w11` selectors and arithmetic forms such as `w8 + 7`, `w8 + 8`, and `w8 - 1`. Later wrappers probe tuple-start handling with low, mid, and high Z registers; `vg1x2` files include an aligned mid-range case (`z4`) while both widths include misaligned high-start cases that intentionally leave final legality details to the assembler. Because the file has `12 wrappers and no runtime body logic, the only control-flow purpose is to create stable assembly anchors for the regex matcher.

## Dependencies
The file includes `test_sme2_acle.h` and relies on its macro/intrinsic declarations. Feature pragmas are significant here: `+sme-b16b16`. The file also has explicit `dg-do assemble` / `dg-do compile` split directives to account for optional architectural support. That combination lets the same source act as both a frontend and backend capability probe.

## Integration Points
This file sits at the boundary between ACLE type resolution and AArch64 SME2 opcode selection. It validates not just `bfsub` emission, but also row-selector normalization into temporary W registers and the tuple-grouping logic that determines how many contiguous Z registers feed a single ZA update.

## Risks
Regex fragility is highest around optional feature gates and scratch-register materialization. BF16, F16, F64, and 64-bit integer forms can fail because the target feature set changed, not because the intrinsic contract changed. Misaligned tuple-start cases are another deliberate risk point: the source wants the assembler to reject or normalize them in a controlled way, so backend motion around those cases can break expectations.

## Test/Build Signals
The file is compile/assemble-only. Success is defined by the `check-function-bodies` matcher plus any `dg-do` gating at the top of the file. There are no runtime assertions, so the test signal is purely whether GCC still chooses the expected instruction family and feature gating for this ZA subtract form.
