# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-21.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-sra-21.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural scalar replacement of aggregates and whether structure fields are split, eliminated, or forwarded correctly. The visible code surface centers on i, n, o. Scenario shaping options include -std=gnu17 -O2.

## Important APIs/data structures
- Functions declared or defined in the testcase: i, n, o.
- Typedef aliases used to pin ABI or call signatures: a, b.
- File-scope objects or declaration anchors: e, ag, af, ai, k, m, am, h, ab, ax, and 3 more.

## Control flow
Execution and optimization pressure flow through i, n, o. Visible statement structure includes 1 `if`.

## Dependencies
Compiler-pass dependencies are explicitly selected by options such as -std=gnu17 -O2. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -std=gnu17 -O2. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-21.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 33 source lines, 583 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), IPA dump or IPA-behavior coverage.
