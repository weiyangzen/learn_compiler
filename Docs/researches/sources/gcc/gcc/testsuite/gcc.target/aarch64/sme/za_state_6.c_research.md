# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/za_state_6.c

## Purpose
This file is a focused code-quality regression for a fresh ZA scope on a branchy function. It checks that GCC emits the required TPIDR2 save plus `smstart`/`smstop` transitions around `out_za`/`in_za`, but still avoids allocating an unnecessary dynamic stack save area in the simple `test20` control-flow shape.

## Important APIs/Data Structures
- The only test body is `test20`, declared `__arm_new("za")`.
- Helper callees are `out_za` and `in_za`, with `private_za` declared but unused in the visible function body.
- The harness is driven by plain `scan-assembler` and `scan-assembler-not` directives rather than full block matching.

## Control Flow
`test20` branches twice on a volatile integer, conditionally calling `out_za` before a middle increment and conditionally calling `in_za` before exit. The test is purposely small so the final asm can be checked for the presence of state-management instructions and the absence of `sub sp, sp, xN` dynamic frame allocation.

## Dependencies
- No headers are included.
- `dg-options -O -fno-optimize-sibling-calls -fomit-frame-pointer` create the compact code shape the scan directives expect.

## Integration Points
This integrates CFG-sensitive SME state creation with frame-layout optimization. It is guarding a specific backend quality issue rather than general correctness.

## Risks
The test is narrow: it proves one branchy idiom does not over-allocate, but it does not generalize to all CFGs. Scan-based absence checks can also become noisy if unrelated prologue changes introduce similar text.

## Test/Build Signals
- Asm scan directives: 4 `scan-assembler`, 1 `scan-assembler-not`.
- Build-shaping options are embedded in the source via `// { dg-options "-O -fno-optimize-sibling-calls -fomit-frame-pointer" }`.
