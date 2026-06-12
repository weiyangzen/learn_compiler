# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-19.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-sra-19.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural scalar replacement of aggregates and whether structure fields are split, eliminated, or forwarded correctly. The visible code surface centers on dk, k, c, m, o. Scenario shaping options include -O2, -msse2" { target ia32, -Wno-psabi" { target powerpc-ibm-aix* powerpc-wrs-vxworks* powerpc-*-elf.

## Important APIs/data structures
- Functions declared or defined in the testcase: dk, k, c, m, o.
- Typedef aliases used to pin ABI or call signatures: vectype.
- File-scope objects or declaration anchors: b, j.
- GCC attributes under test: __vector_size__(16.

## Control flow
Execution and optimization pressure flow through dk, k, c, m, o. Visible statement structure includes 1 `if`.

## Dependencies
Attribute parsing and propagation matter via __vector_size__(16. Compiler-pass dependencies are explicitly selected by options such as -O2, -msse2" { target ia32, -Wno-psabi" { target powerpc-ibm-aix* powerpc-wrs-vxworks* powerpc-*-elf. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2. `dg-additional-options` contributes -msse2" { target ia32, -Wno-psabi" { target powerpc-ibm-aix* powerpc-wrs-vxworks* powerpc-*-elf. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-19.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 33 source lines, 583 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-additional-options` marker(s), attribute coverage, IPA dump or IPA-behavior coverage.
