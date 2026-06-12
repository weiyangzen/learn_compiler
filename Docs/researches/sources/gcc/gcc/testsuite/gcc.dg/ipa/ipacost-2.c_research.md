# Research: sources/gcc/gcc/testsuite/gcc.dg/ipa/ipacost-2.c

## Purpose
This file is a GCC testsuite IPA optimization regression case for `ipacost-2.c`. It is exercised through DejaGnu as a `compile` testcase and encodes its expected compiler behavior directly in inline directives. It focuses on interprocedural constant propagation, cloning, and specialization decisions visible in IPA dumps. The visible code surface centers on t, i_can_be_propagated_fully, i_can_be_propagated_fully2, i_can_not_be_propagated_fully, i_can_not_be_propagated_fully2, main. Scenario shaping options include -O3 -fipa-cp -fipa-cp-clone -fdump-ipa-cp -fno-early-inlining -fno-ipa-sra -fdump-tree-optimized -fno-ipa-icf.

## Important APIs/data structures
- Functions declared or defined in the testcase: t, i_can_be_propagated_fully, i_can_be_propagated_fully2, i_can_not_be_propagated_fully, i_can_not_be_propagated_fully2, main.
- File-scope objects or declaration anchors: array.

## Control flow
Execution and optimization pressure flow through t, i_can_be_propagated_fully, i_can_be_propagated_fully2, i_can_not_be_propagated_fully, i_can_not_be_propagated_fully2, main. Visible statement structure includes 5 `for`. Post-compile validation is driven by pattern checks such as i_can_be_propagated_fully \\(, i_can_be_propagated_fully2 \\(, Creating a specialized node of i_can_be_propagated_fully2, Creating a specialized node of i_can_be_propagated_fully\[./\], and 2 more.

## Dependencies
Compiler-pass dependencies are explicitly selected by options such as -O3 -fipa-cp -fipa-cp-clone -fdump-ipa-cp -fno-early-inlining -fno-ipa-sra -fdump-tree-optimized -fno-ipa-icf. Because this is under `gcc.dg/ipa`, it depends on interprocedural analysis dumps and the pass pipeline staying stable enough for the checked facts to be emitted.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O3 -fipa-cp -fipa-cp-clone -fdump-ipa-cp -fno-early-inlining -fno-ipa-sra -fdump-tree-optimized -fno-ipa-icf. `dg-add-options` contributes bind_pic_locally. `dg-final` appears 6 time(s) to gate execution or verify the final compiler artifact. Checked dump streams or pass outputs include cp, optimized. Artifact integration is expressed through scan patterns such as i_can_be_propagated_fully \\(, i_can_be_propagated_fully2 \\(, Creating a specialized node of i_can_be_propagated_fully2, Creating a specialized node of i_can_be_propagated_fully\[./\], and 2 more. The path `sources/gcc/gcc/testsuite/gcc.dg/ipa/ipacost-2.c` is integrated through the standard `gcc.dg` DejaGnu harness rather than through library-level runtime fixtures.

## Risks
Pattern scans over assembly or dumps are brittle when pass names, dump formatting, or symbol spelling changes. IPA cases are especially sensitive to pass ordering, profitability heuristics, and dump text emitted by interprocedural analyses.

## Test/build signals
Build/test signal summary: 79 source lines, 1889 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-add-options` marker(s), 6 `dg-final` marker(s), artifact scan coverage, IPA dump or IPA-behavior coverage.
