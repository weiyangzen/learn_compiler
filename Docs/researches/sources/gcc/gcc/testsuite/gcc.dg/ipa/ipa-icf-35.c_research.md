# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-icf-35.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-icf-35.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on identical code folding and whether semantically equivalent symbols are merged or kept distinct. The visible code surface centers on f1, f2, main. Scenario shaping options include -O2 -fdump-ipa-icf-optimized-all-all.

## Important APIs/data structures
- Functions declared or defined in the testcase: f1, f2, main.

## Control flow
Execution and optimization pressure flow through f1, f2, main. Visible statement structure includes 1 `return`. Post-compile validation is driven by pattern checks such as Equal symbols: 3, Semantic equality hit:f1/\[0-9+\]+->f2/\[0-9+\]+, Semantic equality hit:c/\[0-9+\]+->d/\[0-9+\]+, Semantic equality hit:a/\[0-9+\]+->b/\[0-9+\]+.

## Dependencies
Compiler-pass dependencies are explicitly selected by options such as -O2 -fdump-ipa-icf-optimized-all-all. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2 -fdump-ipa-icf-optimized-all-all. `dg-final` appears 4 time(s) to gate execution or verify the final compiler artifact. Checked dump streams or pass outputs include icf. Artifact integration is expressed through scan patterns such as Equal symbols: 3, Semantic equality hit:f1/\[0-9+\]+->f2/\[0-9+\]+, Semantic equality hit:c/\[0-9+\]+->d/\[0-9+\]+, Semantic equality hit:a/\[0-9+\]+->b/\[0-9+\]+. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-icf-35.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Pattern scans over assembly or dumps are brittle when pass names, dump formatting, or symbol spelling changes. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 30 source lines, 630 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 4 `dg-final` marker(s), artifact scan coverage, IPA dump or IPA-behavior coverage.
