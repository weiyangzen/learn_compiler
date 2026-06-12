# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/qdecd_pat_u64.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for count-scaled saturating increment/decrement. From the source alone, it is checking that svqdecd_pat_u64, svqdecd_pat, svqdecd_pat_n_u64 lower to `uqdecd, ret, movprfx, mov` with pattern-controlled forms with explicit `SV_*` pattern operands and multiplier coverage. The file-specific surface is `qdecd_pat_u64.c`, so the tested element width/signedness is intentionally encoded in both the intrinsic names and the expected assembly comments.

## Important APIs/Data Structures
Primary interfaces in this file are the ACLE intrinsics svqdecd_pat_u64, svqdecd_pat, svqdecd_pat_n_u64. The harness macros are TEST_UNIFORM_Z, TEST_UNIFORM_S, and the visible data types are svuint64_t, uint64_t. Pattern operands exercised here are SV_POW2, SV_VL1, SV_VL2, SV_VL3, SV_VL4, SV_VL5, SV_VL6, SV_VL7, SV_VL8, SV_VL16, SV_VL32, SV_VL64, SV_VL128, SV_VL256, SV_MUL4, SV_MUL3, SV_ALL. Every test also pairs a type-specific intrinsic with the overloaded alias to ensure both call spellings select the same backend lowering.

## Control Flow
The file defines 44 wrapper tests through TEST_UNIFORM_Z, TEST_UNIFORM_S. Coverage is split into 4 tied and 2 untied register-allocation shapes. Pattern-driven cases iterate over SV_POW2, SV_VL1, SV_VL2, SV_VL3, SV_VL4, SV_VL5, SV_VL6, SV_VL7, SV_VL8, SV_VL16, SV_VL32, SV_VL64, SV_VL128, SV_VL256, SV_MUL4, SV_MUL3, SV_ALL and pair them with multipliers such as 1, 2, 7, 15, and 16.

## Dependencies
The file includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros used to materialize callable test wrappers. It relies on GCC dg directives, especially `check-function-bodies`, to compare emitted assembly against the regex comments embedded above each test. Toolchain support for AArch64 SVE ACLE intrinsics and the `uqdecd, ret, movprfx, mov` instruction family is required for the test to pass.

## Integration Points
This source plugs into the `gcc.target/aarch64/sve/acle/asm` testsuite cluster, where each file validates a narrow lowering contract rather than end-to-end runtime behavior. Its main integration point is the boundary between ACLE overload resolution and the AArch64 backend: the typed intrinsic and the overloaded alias should collapse to the same opcode sequence. The expected `movprfx`/`mov` scaffolding also ties the test to register-allocation and copy-propagation behavior, not just mnemonic selection. Pattern enums are another integration point because frontend constants must survive into backend pattern syntax such as `pow2`, `vl*`, `mul3`, `mul4`, or `all`.

## Risks
- Signedness or element-width mixups would show up immediately as the wrong `sq*`/`uq*` mnemonic or `.b/.h/.s/.d` suffix in the checked assembly.
- Backend copy folding can invalidate the expected tied/untied shape if `movprfx` or scalar `mov` placement changes.
- Pattern lowering is fragile: a bad enum mapping or multiplier encoding would break cases that expect `pow2`, `vl*`, `mul3`, `mul4`, or `all`.

## Test/Build Signals
- This is a compile-only assembly test; success is determined by `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`, not by runtime execution.
- The strongest signal comes from regex-matching wrapper functions such as qdecd_pat_1_u64_tied, qdecd_pat_1_u64_untied, qdecd_pat_2_u64, qdecd_pat_7_u64, and 40 more against the emitted `uqdecd, ret, movprfx, mov` instructions.
- Breadth comes from sweeping many pattern constants in one file, which increases coverage of assembler syntax without needing additional runtime scaffolding.
