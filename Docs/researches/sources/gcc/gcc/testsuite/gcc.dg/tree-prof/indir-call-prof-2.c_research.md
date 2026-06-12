# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-prof/indir-call-prof-2.c

## Purpose
This file is a GCC testsuite profile-guided optimization regression for `indir-call-prof-2.c`. It relies on the default `gcc.dg` harness behavior plus any inline `dg-*` directives present in the file. It focuses on feedback-driven optimization decisions such as AFDO annotation, value profiling, indirect-call promotion, cloning, peeling, or block layout, usually validated through dump scans. The visible entrypoints or helper routines are add1, sub1, do_op, main. Scenario-shaping compiler options include -O2 -fno-early-inlining -fdump-ipa-profile-details -fdump-tree-einline-details.

## Important APIs/data structures
- Functions declared or defined in the file: add1, sub1, do_op, main.
- File-scope objects or declaration anchors: one.

## Control flow
Execution pressure flows through add1, sub1, do_op, main. Visible statement structure includes 1 `for`, 4 `return`. `main` serves as the harness entrypoint that seeds inputs, invokes the reduced reproducer, and leaves result checking to direct comparisons or dump expectations. Post-compile validation also inspects emitted artifacts with patterns such as Inlining using auto-profile add1/. into do_op/. which is transitively inlined to main/, Inlining using auto-profile sub1/. into do_op/. which is transitively inlined to main/, Indirect call -> direct call.* add1 .will resolve by ipa-profile, Indirect call -> direct call.* sub1 .will resolve by ipa-profile.

## Dependencies
Compiler configuration dependencies are selected with -O2 -fno-early-inlining -fdump-ipa-profile-details -fdump-tree-einline-details. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-options` contributes -O2 -fno-early-inlining -fdump-ipa-profile-details -fdump-tree-einline-details. `dg-final` appears 4 time(s) to gate the target or validate the final artifact. Artifact checks scan for patterns such as Inlining using auto-profile add1/. into do_op/. which is transitively inlined to main/, Inlining using auto-profile sub1/. into do_op/. which is transitively inlined to main/, Indirect call -> direct call.* add1 .will resolve by ipa-profile, Indirect call -> direct call.* sub1 .will resolve by ipa-profile. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-prof/indir-call-prof-2.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Any scan over tree, IPA, RTL, or assembler dumps is brittle against pass renaming and harmless formatting churn. The main risk is optimizer drift in feedback-directed decisions such as inlining, indirect-call promotion, value profiling, or cold/hot partitioning.

## Test/build signals
Build/test signal summary: 35 source lines, 1011 bytes, 1 `dg-options` marker(s), 4 `dg-final` marker(s), artifact scan coverage, profile-optimization coverage.
