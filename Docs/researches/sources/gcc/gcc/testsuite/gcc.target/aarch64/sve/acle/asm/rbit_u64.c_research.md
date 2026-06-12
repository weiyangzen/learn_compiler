# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/rbit_u64.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for bit-reversal. From the source alone, it is checking that svrbit_u64_m, svrbit_m, svrbit_u64_z, svrbit_z, svrbit_u64_x, svrbit_x lower to `rbit, ret, mov, movprfx` with predicated merge/zero/`x` variants and their register-move requirements. The file-specific surface is `rbit_u64.c`, so the tested element width/signedness is intentionally encoded in both the intrinsic names and the expected assembly comments.

## Important APIs/Data Structures
Primary interfaces in this file are the ACLE intrinsics svrbit_u64_m, svrbit_m, svrbit_u64_z, svrbit_z, svrbit_u64_x, svrbit_x. The harness macros are TEST_UNIFORM_Z, and the visible data types are svuint64_t. Predicate registers are part of the API surface in the wrapper bodies and regex expectations. Every test also pairs a type-specific intrinsic with the overloaded alias to ensure both call spellings select the same backend lowering.

## Control Flow
The file defines 8 wrapper tests through TEST_UNIFORM_Z. Coverage is split into 8 tied and 3 untied register-allocation shapes. Predicated forms check merge (`_m`), zeroing (`_z`), and `x` variants against the expected `rbit` instruction sequence.

## Dependencies
The file includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros used to materialize callable test wrappers. It relies on GCC dg directives, especially `check-function-bodies`, to compare emitted assembly against the regex comments embedded above each test. Toolchain support for AArch64 SVE ACLE intrinsics and the `rbit, ret, mov, movprfx` instruction family is required for the test to pass.

## Integration Points
This source plugs into the `gcc.target/aarch64/sve/acle/asm` testsuite cluster, where each file validates a narrow lowering contract rather than end-to-end runtime behavior. Its main integration point is the boundary between ACLE overload resolution and the AArch64 backend: the typed intrinsic and the overloaded alias should collapse to the same opcode sequence. The expected `movprfx`/`mov` scaffolding also ties the test to register-allocation and copy-propagation behavior, not just mnemonic selection. Predicate register handling is explicitly part of the contract, so predicate allocation and lane-policy lowering are exercised alongside the data opcodes.

## Risks
- Backend copy folding can invalidate the expected tied/untied shape if `movprfx` or scalar `mov` placement changes.
- Predication-policy regressions can blur merge versus zeroing behavior, especially in cases that require an explicit `movprfx` before `rbit`.

## Test/Build Signals
- This is a compile-only assembly test; success is determined by `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`, not by runtime execution.
- The strongest signal comes from regex-matching wrapper functions such as rbit_u64_m_tied12, rbit_u64_m_tied1, rbit_u64_m_tied2, rbit_u64_m_untied, and 4 more against the emitted `rbit, ret, mov, movprfx` instructions.
- Coverage comes from varying register ties, scalar-versus-vector destinations, and immediate forms inside one translation unit.
