# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/qrdmlsh_lane_s64.c

## Purpose
- This file is a GCC AArch64 SVE2 ACLE assembly regression for saturating rounded doubling multiply-subtract lane forms on signed 64-bit lanes.
- It verifies 7 macro-generated functions that exercise lane-index selection, destination/source aliasing, and high-numbered lane source registers that require extra moves or spills before `sqrdmlsh`.

## Important APIs/data structures
- The harness is expressed through TEST_UNIFORM_Z, TEST_DUAL_LANE_REG from "test_sve_acle.h"; the file itself contains no hand-written functions outside those macro expansions.
- Key SVE types are svint64_t and the main ACLE entry points are svint64_t, svqrdmlsh_lane_s64, svqrdmlsh_lane.
- Representative generated test functions are qrdmlsh_lane_0_s64_tied1, qrdmlsh_lane_0_s64_tied2, qrdmlsh_lane_0_s64_tied3, qrdmlsh_lane_0_s64_untied, qrdmlsh_lane_1_s64, qrdmlsh_lane_z15_s64, and 1 more.
- The expected assembly patterns center on sqrdmlsh, mov, movprfx, str, ldr.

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
- The file defines 7 asm body checks, with representative cases qrdmlsh_lane_0_s64_tied1, qrdmlsh_lane_0_s64_tied2, qrdmlsh_lane_0_s64_tied3, qrdmlsh_lane_0_s64_untied, qrdmlsh_lane_1_s64, and 2 more.
- Passing output must contain the expected opcode family: sqrdmlsh, mov, movprfx, str, ldr.
