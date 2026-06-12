# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/mla_lane_za32_bf16_vg2x4.c

## Purpose
This file is an assembly-shape regression test for the SME2 ACLE lane multiply-accumulate intrinsic `svmla_lane_za32_bf16_vg2x4` on `svbfloat16x4_t` values. It checks that GCC lowers the operation to the `bfmlal` ZA update form for the `za32` accumulator layout and `vg2x4` grouping, rather than drifting to a different opcode, row selector encoding, or register-move strategy.

## Important APIs/Data Structures
- Vector type under test: `svbfloat16x4_t` carrying bfloat16 inputs in a tuple-vector form.
- Primary intrinsic spelling: `svmla_lane_za32_bf16_vg2x4`.
- Reference spelling used in the same wrappers: `svmla_lane_za32_vg2x4`.
- Test harness macros referenced from `test_sme2_acle.h`: `TEST_ZA_LANE` and `TEST_ZA_LANE_Z15`.
- Build/test directives present in this file: `dg-final { check-function-bodies ... }`.

## Control Flow
The file is declarative rather than algorithmic. Each comment block encodes the expected assembly regex for the immediately following wrapper function. The cases walk through constant row selection, row values sourced from general registers, positive and negative row offsets via `add` or `sub`, source tuples that already sit in the preferred Z-register range, and awkward cases that force rematerialization or preservation around registers like `z15`, `z16`, `z17`, or `z22`. The focus stays on the ZA arithmetic instruction and the row/lane addressing around it.

## Dependencies
- `test_sme2_acle.h` for ACLE declarations and macro-generated wrappers.
- GCC AArch64 SME2 code generation that recognizes `svmla_lane_za32_bf16_vg2x4` and emits `bfmlal`.
- Target feature enablement from the surrounding testsuite target configuration.

## Integration Points
This source plugs into `gcc.target/aarch64/sme2/acle-asm`, so it sits on the boundary between ACLE front-end declarations, builtin expansion, register allocation, and the DejaGnu function-body checker. It specifically validates the contract that the tuple or single-vector lane form of `svmla_lane_za32_bf16_vg2x4` remains equivalent to `svmla_lane_za32_vg2x4` while still selecting the `bfmlal` encoding expected for `za32` / `vg2x4`.

## Risks
The test is intentionally sensitive to assembly layout, so harmless backend changes can fail it. The biggest fragility points are register-move placement around awkward operands, stack save/restore around `z15`, and row-offset normalization around `w8`-relative addressing. The file does not exercise runtime numerical correctness; it only checks emitted code shape.

## Test/Build Signals
A passing build emits wrapper bodies whose assembly matches the regex comments and ends with `ret`. Expected positive signals are the `bfmlal` mnemonic, the correct ZA slice notation for `vg2x4`, and the predicted support instructions such as `mov`, `add`, `sub`, or `str`/`ldr`. Negative signals are wrong opcode families, wrong vector-group width, missing feature setup, or extra register traffic that violates `check-function-bodies`.
