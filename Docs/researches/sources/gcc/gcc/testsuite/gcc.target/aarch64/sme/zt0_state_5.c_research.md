# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/zt0_state_5.c

## Purpose
This file is the large code-generation suite for creating a fresh `zt0` scope with `__arm_new("zt0")`. It mirrors the ZA new-scope coverage but for tile register `zt0`, using 11 named tests to check zeroing, save/restore, stack spills, loops, and transitions through private/shared/preserved ZT0 callees.

## Important APIs/Data Structures
- Core helper interfaces are `private_zt0`, `out_zt0`, `in_zt0`, `inout_zt0`, and `preserves_zt0`, combined with `__arm_out("zt0"), __arm_in("zt0"), __arm_inout("zt0"), __arm_preserves("zt0"), __arm_new("zt0")`.
- Representative test labels are `test1, test2, test3, test4, test5, test6, test7, test8, test9, test10, and 1 more`.
- Expected asm markers include `test1, ret, test2, ldr, test3, stp, mov, bl, ldp, test4, and 15 more`.

## Control Flow
The functions build a scenario library very similar to the ZA case: trivial leafs, scalar returns, calls that consume zero-initialized ZT0 contents, save/restore around private calls, repeated out/in sequences, and loop/branch paths that must preserve a newly created tile register state. The test harness inspects the emitted asm skeleton rather than executing the functions.

## Dependencies
- No headers are required in the visible portion; helper calls and attributes drive the behavior.
- `#pragma GCC target "+sme2"` is required because ZT0 is SME2-specific.

## Integration Points
Integration is with GCC's ZT0-specific call-lowering and save/restore logic, including TPIDR2 helper calls and explicit `zero { zt0 }` sequencing.

## Risks
The file is intentionally regex-heavy and can fail on harmless reshaping of prologues or spill slots. It also covers selected control-flow patterns only, not every possible ZT0 interaction in optimized code.

## Test/Build Signals
- Target pragmas present: `#pragma GCC target "+sme2"`.
- Named asm/comment test blocks: 11 (`test1, test2, test3, test4, test5, test6, test7, test8, and 3 more`).
- Uses `check-function-bodies` to match complete emitted asm blocks instead of only spot-checking mnemonics.
- Build-shaping options are embedded in the source via `// { dg-options "-O -fno-optimize-sibling-calls" }`.
- Representative matched asm mnemonics: `test1, ret, test2, ldr, test3, stp, mov, bl, and 17 more`.
