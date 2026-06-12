# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-23.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-sra-23.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural scalar replacement of aggregates and whether structure fields are split, eliminated, or forwarded correctly. The visible code surface centers on bar, foo, entry. Scenario shaping options include -O2.

## Important APIs/data structures
- Functions declared or defined in the testcase: bar, foo, entry.
- `extern` contracts depended on by the testcase: g.
- File-scope objects or declaration anchors: g.
- GCC attributes under test: noinline.

## Control flow
Execution and optimization pressure flow through bar, foo, entry. Visible statement structure includes 1 `if`, 3 `return`.

## Dependencies
Attribute parsing and propagation matter via noinline. The testcase assumes definitions from the harness or companion objects for g. Compiler-pass dependencies are explicitly selected by options such as -O2. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-23.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 24 source lines, 308 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), attribute coverage, IPA dump or IPA-behavior coverage.
