# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/za_state_4.c

## Purpose
This file is the large AArch64 code-generation test for functions that create a fresh ZA scope with `__arm_new("za")`. It uses 23 named test bodies to check prologue/epilogue shape, TPIDR2 save/restore, `smstart`/`smstop`, zero-initialization, stack-frame materialization, loops, and interactions with private/shared/preserved ZA callees.

## Important APIs/Data Structures
- State APIs under test are `__arm_out("za"), __arm_in("za"), __arm_inout("za"), __arm_preserves("za"), __arm_new("za")` and helper callees `private_za`, `out_za`, `in_za`, `inout_za`, and `preserves_za`.
- Representative test labels are `test1, test2, test3, test4, test5, test6, test7, test8, test9, test10, and 13 more`.
- The expected asm vocabulary is dominated by `test1, ret, test2, ldr, test3, stp, mov, bl, ldp, test4, and 32 more`.

## Control Flow
Each `testN` function constructs one calling-context scenario: trivial leafs, returning scalars, creating a zeroed ZA state for `in_za`, saving/restoring state around `private_za`, exercising repeated out/in transitions, and stressing loops or branches that must preserve the new-scope protocol. The file has almost no interest in runtime values; instead `check-function-bodies` matches the exact instruction skeleton for each scenario.

## Dependencies
- No helper headers are required; the file uses builtin state attributes and helper function declarations only.
- `dg-options -O -fno-optimize-sibling-calls -fno-stack-clash-protection` are chosen to stabilize prologue/epilogue emission for regex matching.

## Integration Points
This is a backend integration test spanning call-lowering, frame layout, TPIDR2 helper calls, and SME state machine instructions. It is one of the key tests that proves GCC can materialize a brand-new ZA context around real call sequences.

## Risks
Regex-heavy asm tests are brittle by design: benign reordering or refactoring in prologue generation can fail the test. The file also checks control-flow shape more than data correctness, so it relies on other suites for functional validation of the helper intrinsics themselves.

## Test/Build Signals
- Named asm/comment test blocks: 23 (`test1, test2, test3, test4, test5, test6, test7, test8, and 15 more`).
- Uses `check-function-bodies` to match complete emitted asm blocks instead of only spot-checking mnemonics.
- Build-shaping options are embedded in the source via `// { dg-options "-O -fno-optimize-sibling-calls -fno-stack-clash-protection" }`.
- Representative matched asm mnemonics: `test1, ret, test2, ldr, test3, stp, mov, bl, and 34 more`.
