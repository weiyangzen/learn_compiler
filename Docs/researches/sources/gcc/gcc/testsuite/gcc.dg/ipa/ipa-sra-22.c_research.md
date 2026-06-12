# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-22.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-sra-22.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural scalar replacement of aggregates and whether structure fields are split, eliminated, or forwarded correctly. The visible code surface centers on foo, bar, entry. Scenario shaping options include -O2 -fipa-sra.

## Important APIs/data structures
- Functions declared or defined in the testcase: foo, bar, entry.
- Struct types used as optimizer-visible aggregates: W, Z, S.
- Union types present in the testcase: U.
- File-scope objects or declaration anchors: gw, g.
- GCC attributes under test: noinline.

## Control flow
Execution and optimization pressure flow through foo, bar, entry. Visible statement structure includes 1 `if`, 4 `return`.

## Dependencies
Attribute parsing and propagation matter via noinline. Compiler-pass dependencies are explicitly selected by options such as -O2 -fipa-sra. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2 -fipa-sra. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-22.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 56 source lines, 531 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), attribute coverage, IPA dump or IPA-behavior coverage.
