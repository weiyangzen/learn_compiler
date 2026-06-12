# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-pta-17.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-pta-17.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural points-to analysis and whether pointer targets survive indirect-call and alias reasoning. Scenario shaping options include -O -fipa-pta.

## Important APIs/data structures
- File-scope objects or declaration anchors: i, j.
- GCC attributes under test: alias ("i".

## Control flow
There is little callable surface; the testcase mainly triggers compiler behavior through declarations and directive-checked artifacts. Statement-level control flow is intentionally shallow.

## Dependencies
Attribute parsing and propagation matter via alias ("i". Compiler-pass dependencies are explicitly selected by options such as -O -fipa-pta. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O -fipa-pta. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-pta-17.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 7 source lines, 162 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), attribute coverage, IPA dump or IPA-behavior coverage.
