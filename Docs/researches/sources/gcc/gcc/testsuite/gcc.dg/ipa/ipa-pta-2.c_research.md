# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-pta-2.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-pta-2.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural points-to analysis and whether pointer targets survive indirect-call and alias reasoning. The visible code surface centers on foo, bar, main. Scenario shaping options include -O -fipa-pta -fdump-ipa-pta2-details.

## Important APIs/data structures
- Functions declared or defined in the testcase: foo, bar, main.
- `extern` contracts depended on by the testcase: bar.
- GCC attributes under test: noinline,noclone.

## Control flow
Execution and optimization pressure flow through foo, bar, main. Visible statement structure includes 2 `return`. Post-compile validation is driven by pattern checks such as foo.arg0 = { ESCAPED NONLOCAL }.

## Dependencies
Attribute parsing and propagation matter via noinline,noclone. The testcase assumes definitions from the harness or companion objects for bar. Compiler-pass dependencies are explicitly selected by options such as -O -fipa-pta -fdump-ipa-pta2-details. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O -fipa-pta -fdump-ipa-pta2-details. `dg-final` appears 1 time(s) to gate execution or verify the final compiler artifact. Checked dump streams or pass outputs include pta2. Artifact integration is expressed through scan patterns such as foo.arg0 = { ESCAPED NONLOCAL }. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-pta-2.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Pattern scans over assembly or dumps are brittle when pass names, dump formatting, or symbol spelling changes. Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 24 source lines, 440 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), attribute coverage, artifact scan coverage, IPA dump or IPA-behavior coverage.
