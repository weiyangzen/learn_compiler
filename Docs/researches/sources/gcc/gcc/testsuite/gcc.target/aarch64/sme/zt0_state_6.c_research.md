# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/zt0_state_6.c

## Purpose
This file tests code generation for functions that share `zt0` with their callers. It focuses on when the backend must spill `zt0` around ordinary calls and how it sequences a later `out_zt0` production after returning from a non-SME callee.

## Important APIs/Data Structures
- The relevant state contracts are `__arm_inout("zt0"), __arm_out("zt0")`.
- Helper callees are `inout_zt0`, `out_zt0`, and an ordinary `normal` function.
- Three named bodies `test1, test2, test3` cover the supported scenarios.

## Control Flow
`test1` is the trivial compatible call to `inout_zt0`. `test2` calls a normal function and therefore must store and reload `zt0` around a temporary `smstop`/`smstart` pair. `test3` does the same but then calls `out_zt0`, proving the backend can re-establish the shared state before a producer call.

## Dependencies
- No headers are needed.
- `check-function-bodies` under the SME2 target pragma constrains the spill/reload sequence.

## Integration Points
This is a backend integration point between ZT0 state-sharing rules and ordinary AArch64 call lowering. It ensures the compiler does not lose tile-register contents when crossing into code with no ZT0 contract.

## Risks
The file is concise and therefore narrow. It proves the canonical save/restore pattern but leaves more complex CFGs and multiple normal-call sequences to other tests.

## Test/Build Signals
- Target pragmas present: `#pragma GCC target "+sme2"`.
- Named asm/comment test blocks: 3 (`test1, test2, test3`).
- Uses `check-function-bodies` to match complete emitted asm blocks instead of only spot-checking mnemonics.
- Build-shaping options are embedded in the source via `// { dg-options "-O -fomit-frame-pointer -fno-optimize-sibling-calls" }`.
- Representative matched asm mnemonics: `test1, str, bl, ldr, ret, test2, add, smstop, and 2 more`.
