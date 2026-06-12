# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-pta-11.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-pta-11.c`. It is exercised through DejaGnu as a `link` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural points-to analysis and whether pointer targets survive indirect-call and alias reasoning. The visible code surface centers on foo, main. Scenario shaping options include -O2 -fipa-pta -fdump-ipa-pta2-details.

## Important APIs/data structures
- Functions declared or defined in the testcase: foo, main.
- File-scope objects or declaration anchors: i, j, k, l.

## Control flow
Execution and optimization pressure flow through foo, main. Visible statement structure includes 3 `if`, 2 `return`. Post-compile validation is driven by pattern checks such as p = { i }, q = { j }, r = { ESCAPED NONLOCAL k }, s = { ESCAPED NONLOCAL l }, and 1 more.

## Dependencies
Compiler-pass dependencies are explicitly selected by options such as -O2 -fipa-pta -fdump-ipa-pta2-details. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes link. `dg-options` contributes -O2 -fipa-pta -fdump-ipa-pta2-details. `dg-final` appears 5 time(s) to gate execution or verify the final compiler artifact. Checked dump streams or pass outputs include pta2. Artifact integration is expressed through scan patterns such as p = { i }, q = { j }, r = { ESCAPED NONLOCAL k }, s = { ESCAPED NONLOCAL l }, and 1 more. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-pta-11.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Pattern scans over assembly or dumps are brittle when pass names, dump formatting, or symbol spelling changes. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 35 source lines, 991 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 5 `dg-final` marker(s), artifact scan coverage, IPA dump or IPA-behavior coverage.
