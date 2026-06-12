# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/recps_f16.c

## Purpose
This file is a GCC AArch64 SVE ACLE assembly test for reciprocal estimate/refinement. From the source alone, it is checking that svrecps_f16, svrecps lower to `frecps, ret` with floating-point arithmetic forms across the element width encoded in the file name. The file-specific surface is `recps_f16.c`, so the tested element width/signedness is intentionally encoded in both the intrinsic names and the expected assembly comments.

## Important APIs/Data Structures
Primary interfaces in this file are the ACLE intrinsics svrecps_f16, svrecps. The harness macros are TEST_UNIFORM_Z, and the visible data types are svfloat16_t. Every test also pairs a type-specific intrinsic with the overloaded alias to ensure both call spellings select the same backend lowering.

## Control Flow
The file defines 3 wrapper tests through TEST_UNIFORM_Z. Coverage is split into 3 tied and 1 untied register-allocation shapes.

## Dependencies
The file includes `test_sve_acle.h`, which supplies the `TEST_*` harness macros used to materialize callable test wrappers. It relies on GCC dg directives, especially `check-function-bodies`, to compare emitted assembly against the regex comments embedded above each test. Toolchain support for AArch64 SVE ACLE intrinsics and the `frecps, ret` instruction family is required for the test to pass.

## Integration Points
This source plugs into the `gcc.target/aarch64/sve/acle/asm` testsuite cluster, where each file validates a narrow lowering contract rather than end-to-end runtime behavior. Its main integration point is the boundary between ACLE overload resolution and the AArch64 backend: the typed intrinsic and the overloaded alias should collapse to the same opcode sequence.

## Risks
- These tests are narrow enough that a backend emitting the right arithmetic family but the wrong lane width would still be caught only through the exact regex suffix.

## Test/Build Signals
- This is a compile-only assembly test; success is determined by `dg-final { check-function-bodies "**" "" "-DCHECK_ASM" }`, not by runtime execution.
- The strongest signal comes from regex-matching wrapper functions such as recps_f16_tied1, recps_f16_tied2, recps_f16_untied against the emitted `frecps, ret` instructions.
- Coverage is intentionally narrow and surgical, focusing on a few canonical tied/untied cases for one intrinsic family and element width.
