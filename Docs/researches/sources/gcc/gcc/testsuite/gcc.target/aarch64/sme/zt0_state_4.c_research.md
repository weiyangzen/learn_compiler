# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/zt0_state_4.c

## Purpose
This file is a code-generation test for functions that already share both ZA and ZT0 state with their callers. It verifies when GCC can tail-call compatible helpers directly and when it must spill/reload `zt0` around calls that only share ZA.

## Important APIs/Data Structures
- The state contracts under test are `__arm_inout("za"), __arm_inout("za", "zt0"), __arm_out("zt0"), __arm_in("zt0")`.
- Helper callees include `inout_za`, `inout_za_zt0`, `inout_za_out_zt0`, and `inout_za_in_zt0`.
- The named bodies are `test1, test2, test3`.

## Control Flow
`test1` calls a fully compatible ZA+ZT0 callee and expects a minimal leaf wrapper. `test2` calls a ZA-only callee and therefore must spill `zt0` to memory and reload it around the call. `test3` mixes an input-preserving call, a ZA-only call, and an output-producing call to prove the backend sequences the ZT0 obligations correctly.

## Dependencies
- No headers are needed; the behavior is driven by attributes and call patterns.
- `check-function-bodies` matches the expected spill/reload and call sequencing under `#pragma GCC target "+sme2"`.

## Integration Points
This file exercises the AArch64 backend's ZT0 call convention implementation, especially the interaction between the ZA and ZT0 parts of the state contract.

## Risks
Only three hand-written scenarios are covered, so corner cases in larger CFGs or with different register pressure are left to other tests. The exact spill-slot regexes can also be brittle across frame-layout changes.

## Test/Build Signals
- Target pragmas present: `#pragma GCC target "+sme2"`.
- Named asm/comment test blocks: 3 (`test1, test2, test3`).
- Uses `check-function-bodies` to match complete emitted asm blocks instead of only spot-checking mnemonics.
- Build-shaping options are embedded in the source via `// { dg-options "-O -fomit-frame-pointer -fno-optimize-sibling-calls" }`.
- Representative matched asm mnemonics: `test1, str, bl, ldr, ret, test2, test3`.
