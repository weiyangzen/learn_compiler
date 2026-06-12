# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/stnt1_f32_x4.c

## Purpose
This file is a GCC AArch64 SME2 ACLE code-generation test for non-temporal tuple stores of `svfloat32x4_t` values backed by `float32_t` elements. It verifies that both the typed intrinsic and the overloaded alias map to `stnt1w` for the `x4` tuple form across `34` independently checked wrapper functions.

## Important APIs/Data Structures
- Macro harness: `TEST_STORE_COUNT`.
- Core intrinsics: `svstnt1_f32_x4`, `svstnt1`, `svcntw`, `svstnt1_vnum_f32_x4`, `svstnt1_vnum`.
- Data types under test: `svfloat32x4_t`, `float32_t`.
- Predicate and register groups are part of the API surface because the file explicitly covers `pn0`, `pn7`, `pn8`, `pn15` and low/high Z tuple starts.

## Control Flow
The file is organized as a flat sequence of `TEST_STORE_COUNT` expansions. Early cases cover a base pointer and an scaled register index form. The middle of the file stresses VL-relative displacement formation through `svcntw`, with positive cases such as 1, 2, 3, 4, 28, 32 and negative cases such as 1, 2, 3, 4, 32, 36. Later cases verify tuple-start remapping for high Z registers, predicate remapping when a non-`pn8` source predicate is passed, and `vnum` entry points with both literal and register-supplied vector numbers. There is no runtime path: each generated function exists only so `check-function-bodies` can match its final assembly.

## Dependencies
The only direct include is `test_sme2_acle.h`, which supplies the SME2 declarations and the `TEST_STORE_COUNT` macro expansion. The source also depends on the DejaGnu `dg-final` directive at the top of the file and on the ACLE support for `svcntw` and the `svstnt1*` overload family.

## Integration Points
This test integrates three layers: the ACLE front end that resolves the typed and overloaded `svstnt1` forms, the AArch64 SME2 backend that chooses `stnt1w` addressing modes, and the testsuite regex harness that accepts some alternative register-materialization strategies while still pinning the emitted instruction class.

## Risks
The main fragility is code-generation drift rather than functional correctness. Small backend changes in how VL-scaled offsets are materialized, how predicates are copied into `pn8`-compatible registers, or how high tuple starts are normalized can break the regex even if the generated code remains valid. The explicit `! ilp32` build gate also means this file intentionally does not validate 32-bit ABI interactions.

## Test/Build Signals
Build/test signal is compile-time only. The file uses `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" { target { ! ilp32 } } } } */` to compare assembly under `-DCHECK_ASM`, and there are no executable assertions or runtime checks. A passing result means GCC still emits the expected `stnt1w` forms for the addressed tuple width and element type.
