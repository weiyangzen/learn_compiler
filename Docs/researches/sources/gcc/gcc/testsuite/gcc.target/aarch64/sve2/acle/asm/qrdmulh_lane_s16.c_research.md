# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qrdmulh_lane_s16.c

## Purpose
- This file validates saturating rounded doubling multiply-high lane selection on signed 16-bit lanes.
- It focuses on `sqrdmulh` lane encodings, including tied/untied operands, explicit lane indices, and rematerialization of z8/z15/z16 lane sources into encodable registers.

## Important APIs/data structures
- The harness is expressed through TEST_UNIFORM_Z, TEST_DUAL_LANE_REG from "test_sve_acle.h"; the file itself contains no hand-written functions outside those macro expansions.
- Key SVE types are svint16_t and the main ACLE entry points are svint16_t, svqrdmulh_lane_s16, svqrdmulh_lane.
- Representative generated test functions are qrdmulh_lane_0_s16_tied1, qrdmulh_lane_0_s16_tied2, qrdmulh_lane_0_s16_untied, qrdmulh_lane_1_s16, qrdmulh_lane_2_s16, qrdmulh_lane_3_s16, and 6 more.
- The expected assembly patterns center on sqrdmulh, str, mov, ldr.

## Control flow
- Control flow is declarative rather than algorithmic: the file is a straight sequence of comment-delimited expectations followed by one macro invocation per test case.
- Most cases come in tied and untied destination forms so register allocation and alias handling are part of the contract, not incidental code shape.
- `check-function-bodies` is the terminal oracle, so success depends on the compiled function body matching the regex-like asm block immediately above each macro call.

## Dependencies
- The direct source dependency is "test_sve_acle.h", which supplies the `TEST_*` macros, operand naming conventions, and `CHECK_ASM` plumbing used by every case.
- DejaGNU directives in this file are { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }.

## Integration points
- The file sits at the integration boundary between ACLE front-end intrinsic parsing, overload resolution between typed and overloaded forms, and AArch64 backend instruction selection.
- It also integrates with the testsuite's function-body matcher, which treats the adjacent asm comments as the expected contract for the compiler output.
- Lane forms add pressure on lane-index encoding, legal lane-source register selection, and spill/reload decisions for otherwise non-encodable lane registers such as z8 or z16.

## Risks
- The primary regression risk is mis-encoding the selected lane or introducing illegal lane-source register usage when the source vector lives in a high-numbered register.
- Across all families, the regex-style asm matcher can fail either because code generation regressed semantically or because innocuous register-allocation differences escaped the allowed alternatives in the comment blocks.

## Test/build signals
- Build/test mode is declared by { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }.
- The file defines 12 asm body checks, with representative cases qrdmulh_lane_0_s16_tied1, qrdmulh_lane_0_s16_tied2, qrdmulh_lane_0_s16_untied, qrdmulh_lane_1_s16, qrdmulh_lane_2_s16, and 7 more.
- Passing output must contain the expected opcode family: sqrdmulh, str, mov, ldr.
