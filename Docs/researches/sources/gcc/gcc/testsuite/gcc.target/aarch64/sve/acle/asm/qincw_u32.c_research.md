# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/qincw_u32.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for count-scaled saturating increment/decrement. From the source alone, it is checking that svqincw_u32, svqincw, svqincw_n_u32 lower to `uqincw, ret, movprfx, mov` with fixed-count forms without pattern operands. The file-specific surface is `qincw_u32.c`, so the tested element width/signedness is intentionally encoded in both the intrinsic names and the expected assembly comments.

## Important APIs/Data Structures
Primary interfaces in this file are the ACLE intrinsics svqincw_u32, svqincw, svqincw_n_u32. The harness macros are TEST_UNIFORM_Z, TEST_UNIFORM_S, and the visible data types are svuint32_t, uint32_t. Every test also pairs a type-specific intrinsic with the overloaded alias to ensure both call spellings select the same backend lowering.

## Control Flow
The file defines 12 wrapper tests through TEST_UNIFORM_Z, TEST_UNIFORM_S. Coverage is split into 4 tied and 2 untied register-allocation shapes. Literal-operand coverage includes 1, 2, 7, 15, 16.

## Dependencies
The file includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros used to materialize callable test wrappers. It relies on GCC dg directives, especially `check-function-bodies`, to compare emitted assembly against the regex comments embedded above each test. Toolchain support for AArch64 SVE ACLE intrinsics and the `uqincw, ret, movprfx, mov` instruction family is required for the test to pass.

## Integration Points
This source plugs into the `gcc.target/aarch64/sve/acle/asm` testsuite cluster, where each file validates a narrow lowering contract rather than end-to-end runtime behavior. Its main integration point is the boundary between ACLE overload resolution and the AArch64 backend: the typed intrinsic and the overloaded alias should collapse to the same opcode sequence. The expected `movprfx`/`mov` scaffolding also ties the test to register-allocation and copy-propagation behavior, not just mnemonic selection.

## Risks
- Signedness or element-width mixups would show up immediately as the wrong `sq*`/`uq*` mnemonic or `.b/.h/.s/.d` suffix in the checked assembly.
- Backend copy folding can invalidate the expected tied/untied shape if `movprfx` or scalar `mov` placement changes.

## Test/Build Signals
- This is a compile-only assembly test; success is determined by `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`, not by runtime execution.
- The strongest signal comes from regex-matching wrapper functions such as qincw_1_u32_tied, qincw_1_u32_untied, qincw_2_u32, qincw_7_u32, and 8 more against the emitted `uqincw, ret, movprfx, mov` instructions.
- Coverage comes from varying register ties, scalar-versus-vector destinations, and immediate forms inside one translation unit.
