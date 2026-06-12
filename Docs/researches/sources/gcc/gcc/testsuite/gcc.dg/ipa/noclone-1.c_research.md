# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/noclone-1.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `noclone-1.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural constant propagation, cloning, and specialization decisions visible in IPA dumps. The visible code surface centers on g, f, main. Scenario shaping options include -O3 -fipa-cp -fipa-cp-clone -fdump-ipa-cp -fno-early-inlining.

## Important APIs/data structures
- Functions declared or defined in the testcase: g, f, main.
- File-scope objects or declaration anchors: global_2.
- GCC attributes under test: __noclone__.

## Control flow
Execution and optimization pressure flow through g, f, main. Visible statement structure includes 1 `if`, 1 `return`. Post-compile validation is driven by pattern checks such as versioned function.

## Dependencies
Attribute parsing and propagation matter via __noclone__. Compiler-pass dependencies are explicitly selected by options such as -O3 -fipa-cp -fipa-cp-clone -fdump-ipa-cp -fno-early-inlining. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O3 -fipa-cp -fipa-cp-clone -fdump-ipa-cp -fno-early-inlining. `dg-final` appears 1 time(s) to gate execution or verify the final compiler artifact. Artifact integration is expressed through scan patterns such as versioned function. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/noclone-1.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Pattern scans over assembly or dumps are brittle when pass names, dump formatting, or symbol spelling changes. Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 28 source lines, 485 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), attribute coverage, artifact scan coverage, IPA dump or IPA-behavior coverage.
