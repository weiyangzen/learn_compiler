# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-3.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-3.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. The source-level intent is summarized by: Double constants.. It focuses on interprocedural constant propagation, cloning, and specialization decisions visible in IPA dumps. The visible code surface centers on g, f, main. Scenario shaping options include -O3 -fipa-cp -fipa-cp-clone -fdump-ipa-cp -fno-early-inlining.

## Important APIs/data structures
- Functions declared or defined in the testcase: g, f, main.

## Control flow
Execution and optimization pressure flow through g, f, main. Visible statement structure includes 1 `if`, 1 `for`, 2 `return`. Post-compile validation is driven by pattern checks such as Creating a specialized node of f, replacing param .0 a with const 7, Creating a specialized node of g, replacing param .0 b with const 7, and 1 more.

## Dependencies
Direct header dependencies: <stdio.h>. Compiler-pass dependencies are explicitly selected by options such as -O3 -fipa-cp -fipa-cp-clone -fdump-ipa-cp -fno-early-inlining. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O3 -fipa-cp -fipa-cp-clone -fdump-ipa-cp -fno-early-inlining. `dg-add-options` contributes bind_pic_locally. `dg-final` appears 5 time(s) to gate execution or verify the final compiler artifact. Checked dump streams or pass outputs include cp. Artifact integration is expressed through scan patterns such as Creating a specialized node of f, replacing param .0 a with const 7, Creating a specialized node of g, replacing param .0 b with const 7, and 1 more. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-3.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Pattern scans over assembly or dumps are brittle when pass names, dump formatting, or symbol spelling changes. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 35 source lines, 831 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-add-options` marker(s), 5 `dg-final` marker(s), header coverage, artifact scan coverage, IPA dump or IPA-behavior coverage.
