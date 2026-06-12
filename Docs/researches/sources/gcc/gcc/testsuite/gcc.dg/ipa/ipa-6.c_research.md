# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-6.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-6.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. The source-level intent is summarized by: PR middle-end/29122. It focuses on interprocedural constant propagation, cloning, and specialization decisions visible in IPA dumps. The visible code surface centers on dont_inline, bar, foo, main. Scenario shaping options include -O3 -fipa-cp -fno-early-inlining.

## Important APIs/data structures
- Functions declared or defined in the testcase: dont_inline, bar, foo, main.

## Control flow
Execution and optimization pressure flow through dont_inline, bar, foo, main. Visible statement structure includes 1 `if`, 1 `for`, 2 `return`.

## Dependencies
Compiler-pass dependencies are explicitly selected by options such as -O3 -fipa-cp -fno-early-inlining. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O3 -fipa-cp -fno-early-inlining. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-6.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 33 source lines, 331 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), IPA dump or IPA-behavior coverage.
