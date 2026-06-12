# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-20.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-sra-20.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural scalar replacement of aggregates and whether structure fields are split, eliminated, or forwarded correctly. The visible code surface centers on q, t, main. Scenario shaping options include -O1 -fipa-sra.

## Important APIs/data structures
- Functions declared or defined in the testcase: q, t, main.
- File-scope objects or declaration anchors: h, m, o.

## Control flow
Execution and optimization pressure flow through q, t, main. Visible statement structure includes 3 `if`, 1 `return`.

## Dependencies
Compiler-pass dependencies are explicitly selected by options such as -O1 -fipa-sra. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O1 -fipa-sra. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-20.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 38 source lines, 465 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), IPA dump or IPA-behavior coverage.
