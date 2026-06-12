# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-16.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-sra-16.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. The source-level intent is summarized by: Testing removal of unused parameters in recursive calls.. It focuses on interprocedural scalar replacement of aggregates and whether structure fields are split, eliminated, or forwarded correctly. The visible code surface centers on work_1, work_2, foo, bar_1, baz_1, bax_1, and 4 more. Scenario shaping options include -O2 -fipa-sra -fdump-ipa-sra -fdump-tree-optimized.

## Important APIs/data structures
- Functions declared or defined in the testcase: work_1, work_2, foo, bar_1, baz_1, bax_1, bar_2, baz_2, bax_2, entry.
- `extern` contracts depended on by the testcase: work_1, work_2.
- GCC attributes under test: noinline.

## Control flow
Execution and optimization pressure flow through work_1, work_2, foo, bar_1, baz_1, bax_1, bar_2, baz_2, and 2 more. Visible statement structure includes 2 `if`, 9 `return`. Post-compile validation is driven by pattern checks such as useless, Will remove parameter.

## Dependencies
Attribute parsing and propagation matter via noinline. The testcase assumes definitions from the harness or companion objects for work_1, work_2. Compiler-pass dependencies are explicitly selected by options such as -O2 -fipa-sra -fdump-ipa-sra -fdump-tree-optimized. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2 -fipa-sra -fdump-ipa-sra -fdump-tree-optimized. `dg-final` appears 2 time(s) to gate execution or verify the final compiler artifact. Checked dump streams or pass outputs include optimized. Artifact integration is expressed through scan patterns such as useless, Will remove parameter. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-16.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Pattern scans over assembly or dumps are brittle when pass names, dump formatting, or symbol spelling changes. Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 74 source lines, 1738 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-final` marker(s), attribute coverage, artifact scan coverage, IPA dump or IPA-behavior coverage.
