# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/pext_lane_c32_x2.c

## Purpose
This file is a GCC AArch64 SVE/SVE2 ACLE code-generation test for `svpext_lane_c32_x2`. It verifies that the wrapper functions generated through `TEST_EXTRACT_PN` lower to the expected assembly patterns, especially `mov`, `pext`.

## Important APIs/Data Structures
- Harness macros used: `TEST_EXTRACT_PN`.
- Intrinsics exercised: `svpext_lane_c32_x2`.
- Key vector/scalar types: `svboolx2_t`.
- Expected instruction vocabulary in the comment regexes: `mov`, `pext`.

## Control Flow
- There is no algorithmic runtime control flow in the C source; the file is a sequence of macro-generated single-purpose wrappers consumed by the testsuite assembler checker.
- The file defines 5 named cases: `pext_lane_p2_pn0_0`, `pext_lane_p5_pn7_1`, `pext_lane_p9_pn8_0`, `pext_lane_p12_pn11_1`, `pext_lane_p2_pn15_0`.
- The cases cover predicate-as-counter extraction paths.
- Target selection is refined in-source with `+sve2p1`, `+sme2`, so the wrappers are compiled only when the backend accepts the required extension set.

## Dependencies
- Direct include dependency: `test_sve_acle.h`.
- DejaGNu directives present: `/* { dg-do assemble { target aarch64_asm_sve2p1_ok } } */`, `/* { dg-do compile { target { ! aarch64_asm_sve2p1_ok } } } */`, `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Pragma-gated architectural features: `+sve2p1`, `+sme2`.

## Integration Points
- The file plugs into the GCC testsuite DejaGNu harness, where `check-function-bodies` matches each block comment against the emitted AArch64 assembly for the corresponding wrapper.
- It also validates ACLE front-end naming and overload resolution between explicit and overloaded forms such as `svpext_lane_c32_x2`.
- Predicate and tuple-oriented cases integrate with the SVE predicate register model rather than ordinary Z-register data paths, so they exercise a different lowering surface in the backend.

## Risks
- The test is tightly coupled to exact mnemonic and move-placement choices in the expected assembly (`mov`, `pext`), so benign backend scheduling or register-allocation changes can break it.
- Streaming-compatible target variants are conditionally enabled in-source, so behavior can diverge between ordinary SVE and streaming builds.
- High-numbered architectural registers appear in the coverage, making the test sensitive to save/restore, rematerialization, and temporary register selection details.

## Test/Build Signals
- Build-mode directives: `/* { dg-do assemble { target aarch64_asm_sve2p1_ok } } */`, `/* { dg-do compile { target { ! aarch64_asm_sve2p1_ok } } } */`.
- Final verification directives: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Observed test coverage footprint: 5 wrapper case(s) and 1 intrinsic spelling(s) in this file.
