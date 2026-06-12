# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/rdffr_1.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for FFR state read/write. From the source alone, it is checking that svsetffr, svrdffr, svwrffr lower to `ptrue, ret, mov` with FFR state sequencing through `svsetffr`, `svwrffr`, and `svrdffr`. The file-specific surface is `rdffr_1.c`, so the tested element width/signedness is intentionally encoded in both the intrinsic names and the expected assembly comments.

## Important APIs/Data Structures
Primary interfaces in this file are the ACLE intrinsics svsetffr, svrdffr, svwrffr. The harness macros are TEST_UNIFORM_P_SINGLE, and the visible data types are none in this file. Predicate registers are part of the API surface in the wrapper bodies and regex expectations. Every test also pairs a type-specific intrinsic with the overloaded alias to ensure both call spellings select the same backend lowering.

## Control Flow
The file defines 6 wrapper tests through TEST_UNIFORM_P_SINGLE. The wrappers intentionally sequence stateful calls so dead-result elimination and repeated FFR writes/reads can be observed in emitted assembly.

## Dependencies
The file includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros used to materialize callable test wrappers. It relies on GCC dg directives, especially `check-function-bodies`, to compare emitted assembly against the regex comments embedded above each test. A `dg-skip-if` guard constrains when the test is valid, so harness configuration is part of the dependency surface. Toolchain support for AArch64 SVE ACLE intrinsics and the `ptrue, ret, mov` instruction family is required for the test to pass.

## Integration Points
This source plugs into the `gcc.target/aarch64/sve/acle/asm` testsuite cluster, where each file validates a narrow lowering contract rather than end-to-end runtime behavior. Its main integration point is the boundary between ACLE overload resolution and the AArch64 backend: the typed intrinsic and the overloaded alias should collapse to the same opcode sequence. The expected `movprfx`/`mov` scaffolding also ties the test to register-allocation and copy-propagation behavior, not just mnemonic selection. Predicate register handling is explicitly part of the contract, so predicate allocation and lane-policy lowering are exercised alongside the data opcodes.

## Risks
- Backend copy folding can invalidate the expected tied/untied shape if `movprfx` or scalar `mov` placement changes.
- Because FFR operations are stateful, incorrect DCE or call reordering could silently remove `svrdffr()` reads that the file expects to remain observable.

## Test/Build Signals
- This is a compile-only assembly test; success is determined by `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`, not by runtime execution.
- The strongest signal comes from regex-matching wrapper functions such as setffr_rdffr_1, setffr_rdffr_2, setffr_rdffr_3, wrffr_rdffr_1, and 2 more against the emitted `ptrue, ret, mov` instructions.
- The file also encodes a harness-level build signal through its skip directive, so some configurations should report the test as skipped rather than failed.
- Coverage comes from varying register ties, scalar-versus-vector destinations, and immediate forms inside one translation unit.
