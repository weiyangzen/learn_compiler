# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/qdecw_s64.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for count-scaled saturating increment/decrement. From the source alone, it is checking that svqdecw_n_s64, svqdecw lower to `sqdecw, ret, mov` with fixed-count forms without pattern operands. The file-specific surface is `qdecw_s64.c`, so the tested element width/signedness is intentionally encoded in both the intrinsic names and the expected assembly comments.

## Important APIs/Data Structures
Primary interfaces in this file are the ACLE intrinsics svqdecw_n_s64, svqdecw. The harness macros are TEST_UNIFORM_S, and the visible data types are int64_t. Every test also pairs a type-specific intrinsic with the overloaded alias to ensure both call spellings select the same backend lowering.

## Control Flow
The file defines 6 wrapper tests through TEST_UNIFORM_S. Coverage is split into 2 tied and 1 untied register-allocation shapes. Literal-operand coverage includes 1, 2, 7, 15, 16.

## Dependencies
The file includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros used to materialize callable test wrappers. It relies on GCC dg directives, especially `check-function-bodies`, to compare emitted assembly against the regex comments embedded above each test. Toolchain support for AArch64 SVE ACLE intrinsics and the `sqdecw, ret, mov` instruction family is required for the test to pass.

## Integration Points
This source plugs into the `gcc.target/aarch64/sve/acle/asm` testsuite cluster, where each file validates a narrow lowering contract rather than end-to-end runtime behavior. Its main integration point is the boundary between ACLE overload resolution and the AArch64 backend: the typed intrinsic and the overloaded alias should collapse to the same opcode sequence. The expected `movprfx`/`mov` scaffolding also ties the test to register-allocation and copy-propagation behavior, not just mnemonic selection.

## Risks
- Signedness or element-width mixups would show up immediately as the wrong `sq*`/`uq*` mnemonic or `.b/.h/.s/.d` suffix in the checked assembly.
- Backend copy folding can invalidate the expected tied/untied shape if `movprfx` or scalar `mov` placement changes.

## Test/Build Signals
- This is a compile-only assembly test; success is determined by `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`, not by runtime execution.
- The strongest signal comes from regex-matching wrapper functions such as qdecw_n_1_s64_tied, qdecw_n_1_s64_untied, qdecw_n_2_s64, qdecw_n_7_s64, and 2 more against the emitted `sqdecw, ret, mov` instructions.
- Coverage comes from varying register ties, scalar-versus-vector destinations, and immediate forms inside one translation unit.
