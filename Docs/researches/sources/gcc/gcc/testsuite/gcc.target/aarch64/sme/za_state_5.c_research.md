# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/za_state_5.c

## Purpose
This file is the shared-ZA counterpart to `za_state_4.c`: it tests code generation for functions declared `__arm_inout("za")`. Across 21 named scenarios it verifies that caller-owned ZA state is preserved, temporarily released for private calls when needed, and correctly restored across loops, branches, and mixed helper calls.

## Important APIs/Data Structures
- The helper interface is `private_za`, `out_za`, `in_za`, `inout_za`, and `preserves_za`, together with the state attributes `__arm_out("za"), __arm_in("za"), __arm_inout("za"), __arm_preserves("za")`.
- Detected test labels include `test1, test2, test3, test4, test5, test6, test7, test8, test9, test10, and 11 more`.
- Expected asm markers include `test1, ret, test2, ldr, test3, sub, msr, bl, mrs, smstart, and 29 more`.

## Control Flow
The functions are arranged as a scenario catalog: simple leafs, pointer returns, private-call save/restore paths, shared out/in transitions, hot/cold branches that may or may not touch shared state, and loop bodies that mix `private_za` with `inout_za`. Unlike `__arm_new`, these functions start from a caller-shared ZA contract, so the interesting control flow is when the backend must spill/restore that shared state before crossing into incompatible callees.

## Dependencies
- No header dependencies beyond the builtin state syntax.
- The file relies on `check-function-bodies` under `-O2 -fno-optimize-sibling-calls -fno-stack-clash-protection` to keep the code shape stable enough for matching.

## Integration Points
Integration is with GCC's shared-state calling convention for ZA. It verifies that backend call lowering, TPIDR2 helper insertion, and stack save buffers are all consistent when the current function owns caller-visible ZA contents.

## Risks
Because the file emphasizes exact instruction patterns, it is sensitive to backend cleanup changes. It also validates selected branch/loop idioms rather than every possible CFG shape, so unrepresented patterns could still regress elsewhere.

## Test/Build Signals
- Named asm/comment test blocks: 21 (`test1, test2, test3, test4, test5, test6, test7, test8, and 13 more`).
- Uses `check-function-bodies` to match complete emitted asm blocks instead of only spot-checking mnemonics.
- Build-shaping options are embedded in the source via `// { dg-options "-O2 -fno-optimize-sibling-calls -fno-stack-clash-protection" }`.
- Representative matched asm mnemonics: `test1, ret, test2, ldr, test3, sub, msr, bl, and 31 more`.
