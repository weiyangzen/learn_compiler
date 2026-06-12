# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-4.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipa-sra-4.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural scalar replacement of aggregates and whether structure fields are split, eliminated, or forwarded correctly. The visible code surface centers on ox, ox_ctrl_1, ox_ctrl_2, ox_improved, caller. Scenario shaping options include -O2 -fipa-sra -fno-ipa-pure-const -fdump-ipa-sra -fno-ipa-modref.

## Important APIs/data structures
- Functions declared or defined in the testcase: ox, ox_ctrl_1, ox_ctrl_2, ox_improved, caller.
- File-scope objects or declaration anchors: holder, zzz.
- GCC attributes under test: noinline.

## Control flow
Execution and optimization pressure flow through ox, ox_ctrl_1, ox_ctrl_2, ox_improved, caller. Visible statement structure includes 2 `if`, 4 `return`. Post-compile validation is driven by pattern checks such as Will split parameter.

## Dependencies
Attribute parsing and propagation matter via noinline. Compiler-pass dependencies are explicitly selected by options such as -O2 -fipa-sra -fno-ipa-pure-const -fdump-ipa-sra -fno-ipa-modref. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2 -fipa-sra -fno-ipa-pure-const -fdump-ipa-sra -fno-ipa-modref. `dg-final` appears 1 time(s) to gate execution or verify the final compiler artifact. Artifact integration is expressed through scan patterns such as Will split parameter. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipa-sra-4.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Pattern scans over assembly or dumps are brittle when pass names, dump formatting, or symbol spelling changes. Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 65 source lines, 850 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), attribute coverage, artifact scan coverage, IPA dump or IPA-behavior coverage.
