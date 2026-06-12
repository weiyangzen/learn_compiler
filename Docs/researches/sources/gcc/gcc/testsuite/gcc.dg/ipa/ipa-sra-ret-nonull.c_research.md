# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-ret-nonull.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-sra-ret-nonull.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural scalar replacement of aggregates and whether structure fields are split, eliminated, or forwarded correctly. The visible code surface centers on foo, bar, get_charp, main. Scenario shaping options include -O2 -fdump-ipa-sra-details.

## Important APIs/data structures
- Functions declared or defined in the testcase: foo, bar, get_charp, main.
- File-scope objects or declaration anchors: gp, gq, buf.
- GCC attributes under test: returns_nonnull, noinline, noipa.

## Control flow
Execution and optimization pressure flow through foo, bar, get_charp, main. Visible statement structure includes 5 `return`. Post-compile validation is driven by pattern checks such as Will SKIP return..

## Dependencies
Attribute parsing and propagation matter via returns_nonnull, noinline, noipa. Compiler-pass dependencies are explicitly selected by options such as -O2 -fdump-ipa-sra-details. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2 -fdump-ipa-sra-details. `dg-final` appears 1 time(s) to gate execution or verify the final compiler artifact. Artifact integration is expressed through scan patterns such as Will SKIP return.. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-ret-nonull.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Pattern scans over assembly or dumps are brittle when pass names, dump formatting, or symbol spelling changes. Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 40 source lines, 620 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), attribute coverage, artifact scan coverage, IPA dump or IPA-behavior coverage.
