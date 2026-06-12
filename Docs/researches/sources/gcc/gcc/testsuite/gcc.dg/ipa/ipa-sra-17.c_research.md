# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-17.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-sra-17.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural scalar replacement of aggregates and whether structure fields are split, eliminated, or forwarded correctly. The visible code surface centers on foo_1, baz_1, bar_1, inter_1, foo_2, baz_2, and 1 more. Scenario shaping options include -O2 -fdump-ipa-sra -fdump-tree-optimized.

## Important APIs/data structures
- Functions declared or defined in the testcase: foo_1, baz_1, bar_1, inter_1, foo_2, baz_2, bar_2.
- `extern` contracts depended on by the testcase: extern_leaf.
- Macro fixtures shaping the stress pattern: DOIT, DONT.
- GCC attributes under test: noinline.

## Control flow
Execution and optimization pressure flow through foo_1, baz_1, bar_1, inter_1, foo_2, baz_2, bar_2. Visible statement structure includes 2 `if`, 13 `return`. Post-compile validation is driven by pattern checks such as return;, Will remove return value.

## Dependencies
Attribute parsing and propagation matter via noinline. The testcase assumes definitions from the harness or companion objects for extern_leaf. Compiler-pass dependencies are explicitly selected by options such as -O2 -fdump-ipa-sra -fdump-tree-optimized. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2 -fdump-ipa-sra -fdump-tree-optimized. `dg-final` appears 2 time(s) to gate execution or verify the final compiler artifact. Artifact integration is expressed through scan patterns such as return;, Will remove return value. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-17.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Pattern scans over assembly or dumps are brittle when pass names, dump formatting, or symbol spelling changes. Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 102 source lines, 1608 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-final` marker(s), attribute coverage, artifact scan coverage, IPA dump or IPA-behavior coverage.
