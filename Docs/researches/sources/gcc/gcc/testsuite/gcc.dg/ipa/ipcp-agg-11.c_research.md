# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipcp-agg-11.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipcp-agg-11.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural constant propagation, cloning, and specialization decisions visible in IPA dumps. The visible code surface centers on blah, foo_v, foo_r, goo_v, goo_r, entry. Scenario shaping options include -O3 -fno-ipa-sra -fdump-ipa-cp-details -fno-early-inlining.

## Important APIs/data structures
- Functions declared or defined in the testcase: blah, foo_v, foo_r, goo_v, goo_r, entry.
- Macro fixtures shaping the stress pattern: foo_body.
- Struct types used as optimizer-visible aggregates: S.
- GCC attributes under test: noinline.

## Control flow
Execution and optimization pressure flow through blah, foo_v, foo_r, goo_v, goo_r, entry. Visible statement structure includes 1 `for`. Post-compile validation is driven by pattern checks such as offset: 0, type: int, CONST: 1, offset: 32, type: int, PASS THROUGH: 0, op plus_expr 5, offset: 64, type: int, LOAD AGG: 1 \\\[offset: 32, by value], op negate_expr, offset: 0, type: int, CONST: 101, and 4 more.

## Dependencies
Attribute parsing and propagation matter via noinline. Compiler-pass dependencies are explicitly selected by options such as -O3 -fno-ipa-sra -fdump-ipa-cp-details -fno-early-inlining. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O3 -fno-ipa-sra -fdump-ipa-cp-details -fno-early-inlining. `dg-add-options` contributes bind_pic_locally. `dg-final` appears 8 time(s) to gate execution or verify the final compiler artifact. Checked dump streams or pass outputs include cp. Artifact integration is expressed through scan patterns such as offset: 0, type: int, CONST: 1, offset: 32, type: int, PASS THROUGH: 0, op plus_expr 5, offset: 64, type: int, LOAD AGG: 1 \\\[offset: 32, by value], op negate_expr, offset: 0, type: int, CONST: 101, and 4 more. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipcp-agg-11.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Pattern scans over assembly or dumps are brittle when pass names, dump formatting, or symbol spelling changes. Attribute semantics are central, so parser or propagation refactors can invalidate the expectation. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 77 source lines, 1709 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-add-options` marker(s), 8 `dg-final` marker(s), attribute coverage, artifact scan coverage, IPA dump or IPA-behavior coverage.
