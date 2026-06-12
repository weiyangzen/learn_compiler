# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/qdecp_u64.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for count-scaled saturating increment/decrement. From the source alone, it is checking that svqdecp_u64, svqdecp, svqdecp_n_u64_b8, svqdecp_b8, svqdecp_n_u64_b16, svqdecp_b16, and 4 more lower to `uqdecp, ret, movprfx, mov` with predicate-count forms that consume `p0` and check predicated population-based updates. The file-specific surface is `qdecp_u64.c`, so the tested element width/signedness is intentionally encoded in both the intrinsic names and the expected assembly comments.

## Important APIs/Data Structures
Primary interfaces in this file are the ACLE intrinsics svqdecp_u64, svqdecp, svqdecp_n_u64_b8, svqdecp_b8, svqdecp_n_u64_b16, svqdecp_b16, and 4 more. The harness macros are TEST_UNIFORM_Z, TEST_UNIFORM_S, and the visible data types are svuint64_t, uint64_t. Predicate registers are part of the API surface in the wrapper bodies and regex expectations. Every test also pairs a type-specific intrinsic with the overloaded alias to ensure both call spellings select the same backend lowering.

## Control Flow
The file defines 10 wrapper tests through TEST_UNIFORM_Z, TEST_UNIFORM_S. Coverage is split into 10 tied and 5 untied register-allocation shapes. The generated functions pass predicate registers directly so the regex can verify the exact predicate-sensitive opcode form.

## Dependencies
The file includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros used to materialize callable test wrappers. It relies on GCC dg directives, especially `check-function-bodies`, to compare emitted assembly against the regex comments embedded above each test. Toolchain support for AArch64 SVE ACLE intrinsics and the `uqdecp, ret, movprfx, mov` instruction family is required for the test to pass.

## Integration Points
This source plugs into the `gcc.target/aarch64/sve/acle/asm` testsuite cluster, where each file validates a narrow lowering contract rather than end-to-end runtime behavior. Its main integration point is the boundary between ACLE overload resolution and the AArch64 backend: the typed intrinsic and the overloaded alias should collapse to the same opcode sequence. The expected `movprfx`/`mov` scaffolding also ties the test to register-allocation and copy-propagation behavior, not just mnemonic selection. Predicate register handling is explicitly part of the contract, so predicate allocation and lane-policy lowering are exercised alongside the data opcodes.

## Risks
- Signedness or element-width mixups would show up immediately as the wrong `sq*`/`uq*` mnemonic or `.b/.h/.s/.d` suffix in the checked assembly.
- Backend copy folding can invalidate the expected tied/untied shape if `movprfx` or scalar `mov` placement changes.
- Predicate-population instructions are easy to mis-lower if the compiler confuses them with vector-length-count forms; this file exists to keep those opcode families distinct.

## Test/Build Signals
- This is a compile-only assembly test; success is determined by `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`, not by runtime execution.
- The strongest signal comes from regex-matching wrapper functions such as qdecp_u64_tied, qdecp_u64_untied, qdecp_n_u64_b8_tied, qdecp_n_u64_b8_untied, and 6 more against the emitted `uqdecp, ret, movprfx, mov` instructions.
- Coverage comes from varying register ties, scalar-versus-vector destinations, and immediate forms inside one translation unit.
