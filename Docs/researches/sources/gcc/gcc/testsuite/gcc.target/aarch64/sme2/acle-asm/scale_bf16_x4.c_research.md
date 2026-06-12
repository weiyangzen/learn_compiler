# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/scale_bf16_x4.c

## Purpose
This file is a GCC AArch64 SME2 ACLE assembly test for floating-point scale op. It defines 16 focused test cases that call svscale, svscale_bf16_x4, svscale_single_bf16_x4 and then checks that compilation lowers them to the expected bfscale, mov patterns over 4-vector tuple forms, scalar-shift single-lane forms using 16-bit elements. The file adds `#pragma GCC target "+sve-bfscale"` to enable the required feature set.

## Important APIs/Data Structures
- ACLE intrinsics under test: svscale, svscale_bf16_x4, svscale_single_bf16_x4.
- Test harness macros used: TEST_DUAL_XN, TEST_XN_SINGLE, TEST_XN_SINGLE_AWKWARD, TEST_XN_SINGLE_Z15; these macros synthesize wrapper functions whose bodies are matched by `check-function-bodies` comments.
- Key expected instructions: bfscale, mov; surrounding `mov`, `add`, or `sub` setup is part of the acceptance criteria when present.
- Data-structure focus: tuple vector types plus single-lane companion vectors, used to verify both full-tuple and scalar-lane operand forms.

## Control Flow
- Each `TEST_*` macro expands to a tiny wrapper that evaluates one intrinsic call and immediately returns the result; there is no runtime branching beyond whatever address or register shuffling the compiler introduces.
- The flow mirrors the rounded-shift tests: first verify direct tuple execution, then verify single-lane exponent forms, and finally exercise awkward register allocations that require temporary moves without changing the core opcode.
- Representative wrapper labels in this file include bfscale_z0_z0_z4, bfscale_z4_z4_z0, bfscale_z18_z18_z4, bfscale_z23_z23_z28.

## Dependencies
- Local dependency: `test_sme2_acle.h`, which supplies the `TEST_*` macro definitions and the ACLE type aliases referenced in each wrapper.
- Target feature dependency: `#pragma GCC target "+sve-bfscale"` requests the architectural extension needed by the intrinsic lowering path.
- DejaGnu dependency: `dg-final { check-function-bodies ... }` drives regex matching against generated assembly.
- The bfloat16 scale variants additionally depend on assembler support for `bfscale`, which is gated separately from generic SME2 lowering.

## Integration Points
- Front-end integration: the C parser and AArch64 ACLE builtin mapping must recognize every intrinsic in this file and assign the correct tuple or vector type.
- Middle-end/back-end integration: register allocation and AArch64 SME2 instruction selection must preserve tuple grouping, tile indices, and predicate/register constraints while still producing the regex-matched instruction sequence.
- Tuple/single-lane integration point: scalar control operands must be accepted from ordinary Z registers and, when necessary, copied into encodable registers without changing semantics.

## Risks
- These tests are regex-based assembly checks, so they can miss semantic problems that still happen to print the same mnemonic sequence, and they can also fail on benign scheduler or register-allocation changes if the regexes are too tight.
- Feature gating is a real risk here: missing FP8 or BFScale enablement can make the intrinsic parse correctly while failing later in assembly or selecting a fallback sequence.
- Awkward destination register cases depend on register shuffles remaining legal; backend changes around tuple move legalization are likely to surface here first.

## Test/Build Signals
- Primary signal: `check-function-bodies` validates 16 wrapper functions against regexes that require bfscale, mov.
- Build mode signal: the file relies on default compilation plus the final assembly-body matcher.
- Feature signal: the file locally requests `+sve-bfscale`, so successful assembly implies the toolchain advertises that extension path.
- Coverage signal: both direct tuple operands and single-lane control variants are exercised, along with awkward register groups that force legalization moves.
