# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/luti4_bf16_x2.c

## Purpose
This file validates the ACLE lookup-table intrinsic `luti4_bf16_x2` against the dedicated SVE2 LUT instruction encoding. It concentrates on legal lane immediates and, where applicable, tuple register grouping for `luti4`.

## Important APIs/Data Structures
- Harness macros used: `TEST_1X2_NARROW`.
- ACLE entry points visible in this file include `svbfloat16_t`, `svbfloat16x2_t`, `svuint8_t`, `svluti4_lane_bf16_x2`, `svluti4_lane`.
- Data types exercised: `svbfloat16_t`, `svbfloat16x2_t`, `svuint8_t`.

## Control Flow
- The file is declarative: each block comment defines the expected assembly regex for one generated function, and the following harness macro instantiates a typed and overloaded intrinsic call pair to compare against that expectation.
- Cases are organized around minimum and maximum legal lane indices, plus tied or misaligned tuple/register selections where relevant.
- Named cases in source order: `luti4_min_idx_aligned_test`, `luti4_max_idx_aligned_test`, `luti4_min_idx_misaligned_test`, `luti4_max_idx_misaligned_test`.

## Dependencies
- `test_sve_acle.h` supplies the harness macros used to materialize each test function.
- DejaGnu directives in the file control feature gating, skip behavior, and assembly-body verification.
- Local `#pragma GCC target` settings enable the architectural extension required by the intrinsic family.
- `STREAMING_COMPATIBLE` conditionals alter coverage in streaming mode, either by skipping the file or by adding `+sme2` when streaming-compatible encodings are intended to work.

## Integration Points
- The file integrates with GCC's AArch64 ACLE lowering path by comparing typed intrinsics with overloaded aliases inside the same harness macro.
- It ties the front-end intrinsic parser to the LUT backend encodings, including lane-immediate legality and tuple register allocation.

## Risks
- Lane-immediate and tuple-alignment handling are brittle because only a small set of legal indices and register groupings are accepted by the ISA.
- These tests do not validate runtime lookup results; they only ensure the intrinsic resolves to the correct `luti*` encoding.

## Test/Build Signals
- DejaGnu directives present: `{ dg-do assemble { target aarch64_asm_lut_ok } }`; `{ dg-do compile { target { ! aarch64_asm_lut_ok } } }`; `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- Target pragmas present: `+sve2+lut`; `+sme2`.
- Assembly matching is centered on these mnemonics: `luti4` x4.
- Test-case count: 4 macro-expanded functions.
