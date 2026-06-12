# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-14.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-sra-14.c`. It is exercised through DejaGnu as a `run` testcase and encodes its expected compiler behavior directly in inline directives. The source-level intent is summarized by: Check of a transitive recursive structure split.. It focuses on interprocedural scalar replacement of aggregates and whether structure fields are split, eliminated, or forwarded correctly. The visible code surface centers on check, bar, foo, main. Scenario shaping options include -O2 -fipa-sra -fdump-ipa-sra.

## Important APIs/data structures
- Functions declared or defined in the testcase: check, bar, foo, main.
- Struct types used as optimizer-visible aggregates: S.
- File-scope objects or declaration anchors: done.
- GCC attributes under test: noipa, noinline.
- GCC builtins referenced directly: __builtin_abort.

## Control flow
Execution and optimization pressure flow through check, bar, foo, main. Visible statement structure includes 2 `if`, 1 `return`. Runtime-oriented cases usually funnel to `main`, then fail by returning the wrong value or by calling `abort`/builtin termination helpers. Post-compile validation is driven by pattern checks such as Will split parameter, component at byte offset.

## Dependencies
Builtin semantic dependencies: __builtin_abort. Attribute parsing and propagation matter via noipa, noinline. Compiler-pass dependencies are explicitly selected by options such as -O2 -fipa-sra -fdump-ipa-sra. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes run. `dg-options` contributes -O2 -fipa-sra -fdump-ipa-sra. `dg-final` appears 2 time(s) to gate execution or verify the final compiler artifact. Artifact integration is expressed through scan patterns such as Will split parameter, component at byte offset. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-14.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Pattern scans over assembly or dumps are brittle when pass names, dump formatting, or symbol spelling changes. Builtin folding and front-end special handling are part of the contract, making the case sensitive to constant-folding and expansion changes. Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 62 source lines, 990 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-final` marker(s), builtin coverage, attribute coverage, artifact scan coverage, IPA dump or IPA-behavior coverage.
