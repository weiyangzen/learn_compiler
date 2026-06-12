# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/mla_lane_za32_f16_vg2x1.c

## Purpose
This file is an assembly-shape regression test for the SME2 ACLE lane multiply-accumulate intrinsic `svmla_lane_za32_f16_vg2x1` on `svfloat16_t` values. It checks that GCC lowers the operation to the `fmlal` ZA update form for the `za32` accumulator layout and `vg2x1` grouping, rather than drifting to a different opcode, row selector encoding, or register-move strategy.

## Important APIs/Data Structures
- Vector type under test: `svfloat16_t` carrying float16 inputs in a single-vector form.
- Primary intrinsic spelling: `svmla_lane_za32_f16_vg2x1`.
- Reference spelling used in the same wrappers: `svmla_lane_za32_vg2x1`.
- Test harness macros referenced from `test_sme2_acle.h`: `TEST_ZA_X1`.
- Build/test directives present in this file: `dg-final { check-function-bodies ... }`.

## Control Flow
The file is declarative rather than algorithmic. Each comment block encodes the expected assembly regex for the immediately following wrapper function. The cases walk through constant row selection, row values sourced from general registers, positive and negative row offsets via `add` or `sub`, source vectors already in favorable registers, and awkward cases that force rematerialization around operands like `z16` or general registers above `w7`. The focus stays on the ZA arithmetic instruction and the row/lane addressing around it.

## Dependencies
- `test_sme2_acle.h` for ACLE declarations and macro-generated wrappers.
- GCC AArch64 SME2 code generation that recognizes `svmla_lane_za32_f16_vg2x1` and emits `fmlal`.
- Target feature enablement from the surrounding testsuite target configuration.

## Integration Points
This source plugs into `gcc.target/aarch64/sme2/acle-asm`, so it sits on the boundary between ACLE front-end declarations, builtin expansion, register allocation, and the DejaGnu function-body checker. It specifically validates the contract that the lane form of `svmla_lane_za32_f16_vg2x1` remains equivalent to `svmla_lane_za32_vg2x1` while still selecting the `fmlal` encoding expected for `za32` / `vg2x1`.

## Risks
The test is intentionally sensitive to assembly layout, so harmless backend changes can fail it. The main fragility points are row-offset normalization, register rematerialization around `z16`, and allocator choices for row values such as `w12`. The file does not exercise runtime numerical correctness; it only checks emitted code shape.

## Test/Build Signals
A passing build emits wrapper bodies whose assembly matches the regex comments and ends with `ret`. Expected positive signals are the `fmlal` mnemonic, the correct ZA slice notation for `vg2x1`, and the predicted support instructions such as `mov`, `add`, or `sub`. Negative signals are wrong opcode families, wrong accumulator slice widths, missing remaps, or extra register traffic that violates `check-function-bodies`.
