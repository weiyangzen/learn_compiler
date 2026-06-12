# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/mla_lane_za32_mf8_vg4x1.c

## Purpose
This file is an assembly-shape regression test for the SME2 ACLE lane multiply-accumulate intrinsic `svmla_lane_za32_mf8_vg4x1_fpm` on `svmfloat8_t` values. It checks that GCC lowers the operation to the `fmlall` ZA update form for the `za32` accumulator layout and `vg4x1` grouping, rather than drifting to a different opcode, row selector encoding, or register-move strategy.

## Important APIs/Data Structures
- Vector type under test: `svmfloat8_t` carrying mfloat8 inputs in a single-vector form.
- Primary intrinsic spelling: `svmla_lane_za32_mf8_vg4x1_fpm`.
- Reference spelling used in the same wrappers: `svmla_lane_za32_vg4x1_fpm`.
- Test harness macros referenced from `test_sme2_acle.h`: `TEST_ZA_X1`.
- Build/test directives present in this file: explicit `dg-do assemble` / fallback `dg-do compile` gating, `#pragma GCC target "+sme+sme-f8f32"`, `dg-final { check-function-bodies ... }`.

## Control Flow
The file is declarative rather than algorithmic. Each comment block encodes the expected assembly regex for the immediately following wrapper function. The cases walk through constant row selection, row values sourced from general registers, positive and negative row offsets via `add` or `sub`, source vectors already in favorable registers, and awkward cases that force rematerialization around `z16` or row values like `w12`. For mfloat8 variants, every case also expects an `msr fpmr, x1` setup before the arithmetic instruction.

## Dependencies
- `test_sme2_acle.h` for ACLE declarations and macro-generated wrappers.
- GCC AArch64 SME2 code generation that recognizes `svmla_lane_za32_mf8_vg4x1_fpm` and emits `fmlall`.
- Target feature enablement from the file-local pragma and DejaGnu gating.

## Integration Points
This source plugs into `gcc.target/aarch64/sme2/acle-asm`, so it sits on the boundary between ACLE front-end declarations, builtin expansion, register allocation, and the DejaGnu function-body checker. It specifically validates the contract that the lane form of `svmla_lane_za32_mf8_vg4x1_fpm` remains equivalent to `svmla_lane_za32_vg4x1_fpm` while still selecting the `fmlall` encoding expected for `za32` / `vg4x1`.

## Risks
The test is intentionally sensitive to assembly layout, so harmless backend changes can fail it. The main fragility points are FPMR setup ordering, row-offset normalization, and register rematerialization around `z16` or high-numbered row registers. The file does not exercise runtime numerical correctness; it only checks emitted code shape.

## Test/Build Signals
A passing build emits wrapper bodies whose assembly matches the regex comments and ends with `ret`. Expected positive signals are the `fmlall` mnemonic, the correct ZA slice notation for `vg4x1`, the required `msr fpmr, x1`, and the predicted support instructions such as `mov`, `add`, or `sub`. Negative signals are wrong opcode families, wrong accumulator slice widths, missing feature setup, or extra register traffic that violates `check-function-bodies`.
