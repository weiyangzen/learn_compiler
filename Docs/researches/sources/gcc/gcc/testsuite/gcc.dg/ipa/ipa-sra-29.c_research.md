# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-29.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-sra-29.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural scalar replacement of aggregates and whether structure fields are split, eliminated, or forwarded correctly. The visible code surface centers on baz, bar, foo. Scenario shaping options include -O2 -fdump-ipa-sra-details.

## Important APIs/data structures
- Functions declared or defined in the testcase: baz, bar, foo.
- `extern` contracts depended on by the testcase: gp.
- Struct types used as optimizer-visible aggregates: S.
- File-scope objects or declaration anchors: gp.
- GCC attributes under test: noinline.
- GCC builtins referenced directly: __builtin_abort.

## Control flow
Execution and optimization pressure flow through baz, bar, foo. Visible statement structure includes 1 `if`, 2 `return`. Post-compile validation is driven by pattern checks such as Variable constructed just to be passed to calls.

## Dependencies
Builtin semantic dependencies: __builtin_abort. Attribute parsing and propagation matter via noinline. The testcase assumes definitions from the harness or companion objects for gp. Compiler-pass dependencies are explicitly selected by options such as -O2 -fdump-ipa-sra-details. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2 -fdump-ipa-sra-details. `dg-final` appears 1 time(s) to gate execution or verify the final compiler artifact. Checked dump streams or pass outputs include sra. Artifact integration is expressed through scan patterns such as Variable constructed just to be passed to calls. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-29.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Pattern scans over assembly or dumps are brittle when pass names, dump formatting, or symbol spelling changes. Builtin folding and front-end special handling are part of the contract, making the case sensitive to constant-folding and expansion changes. Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 38 source lines, 487 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), builtin coverage, attribute coverage, artifact scan coverage, IPA dump or IPA-behavior coverage.
