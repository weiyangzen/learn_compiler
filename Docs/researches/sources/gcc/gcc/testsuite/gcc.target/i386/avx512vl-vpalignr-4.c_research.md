# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512vl-vpalignr-4.c

## Purpose
This is a compile-only GCC i386 AVX512VL testcase that exercises the `vpalignr`, `vpshufd`, `vpermilps`, `vpermilpd` code-generation path under the x86 intrinsic front end. The file drives lowering from C intrinsics to masked, zero-masked, or plain XMM/YMM instructions and uses DejaGNU assembler scans to check that the expected encoding family is emitted at `-O2`.

## Important APIs/Data Structures
Functions declared in the file: `f1`, `f2`, `f3`, `f4`, `f5`, `f6`. The file also uses explicit register pinning or empty `asm volatile` barriers to keep chosen vector results live for final instruction selection checks.

## Control Flow
`f1` is a straight-line test entry point with no branches so the optimizer and backend see a predictable instruction-selection pattern. `f2` is a straight-line test entry point with no branches so the optimizer and backend see a predictable instruction-selection pattern. `f3` is a straight-line test entry point with no branches so the optimizer and backend see a predictable instruction-selection pattern. Inline asm barriers prevent GCC from discarding or freely reshaping intermediate vector values, which makes the final scan-assembler expectations more stable.

## Dependencies
Compiler flags come from `/* { dg-options "-O2 -mavx512vl -mno-avx512bw -masm=att" } */`. Backend expectations are coupled to assembler spellings for `vpalignr`, `vpshufd`, `vpermilps`, `vpermilpd`.

## Integration Points
The file integrates with DejaGNU through its `dg-*` comments, so it is run by the GCC testsuite rather than by an ad hoc build script. Pinned-register inline asm ties the test to register allocation details, which is intentional because the file is asserting a very specific backend outcome.

## Risks
Because this file is compile-only, it can miss semantic or execution bugs that still happen to produce the expected opcode family in assembly. `scan-assembler` regexes are sensitive to backend formatting and mnemonic selection, so harmless instruction scheduling or syntax changes can turn into testcase churn. Explicit register naming makes the test more brittle across backend changes, but that brittleness is also what lets it check higher register numbers or specific encodings.

## Test/Build Signals
- Mode: `/* { dg-do compile { target { ! ia32 } } } */`
- Options: `/* { dg-options "-O2 -mavx512vl -mno-avx512bw -masm=att" } */`
- Assembly checks: 6 `scan-assembler` or `scan-assembler-times` directive(s) covering `vpalignr`, `vpshufd`, `vpermilps`, `vpermilpd`.
- The executable probe surface is the small set of local test entry points: `f1`, `f2`, `f3`, `f4`, `f5`, `f6`.
