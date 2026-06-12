# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-prof/afdo-vpt-earlyinline.c

## Purpose
This file is a GCC testsuite profile-guided optimization regression for `afdo-vpt-earlyinline.c`. It relies on the default `gcc.dg` harness behavior plus any inline `dg-*` directives present in the file. It focuses on feedback-driven optimization decisions such as AFDO annotation, value profiling, indirect-call promotion, cloning, peeling, or block layout, usually validated through dump scans. The visible entrypoints or helper routines are reta, test, main. Scenario-shaping compiler options include -O2 -fdump-ipa-afdo-details -fdump-tree-einline-details --param early-inlining-insns=1.

## Important APIs/data structures
- Functions declared or defined in the file: reta, test, main.
- Struct types carrying optimizer-visible layout: wrapptr.
- File-scope objects or declaration anchors: array.
- GCC builtins referenced directly: __builtin_printf.

## Control flow
Execution pressure flows through reta, test, main. Visible statement structure includes 1 `if`, 2 `for`, 2 `return`. `main` serves as the harness entrypoint that seeds inputs, invokes the reduced reproducer, and leaves result checking to direct comparisons or dump expectations. Post-compile validation also inspects emitted artifacts with patterns such as Inlining using auto-profile test, Checking indirect call -> direct call ret_, looks good, array.pos_.

## Dependencies
Builtin semantics matter for __builtin_printf. Profile data availability is required through -fauto-profile. Compiler configuration dependencies are selected with -O2 -fdump-ipa-afdo-details -fdump-tree-einline-details --param early-inlining-insns=1. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-options` contributes -O2 -fdump-ipa-afdo-details -fdump-tree-einline-details --param early-inlining-insns=1. `dg-require-profiling` contributes -fauto-profile. `dg-final` appears 4 time(s) to gate the target or validate the final artifact. Artifact checks scan for patterns such as Inlining using auto-profile test, Checking indirect call -> direct call ret_, looks good, array.pos_. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-prof/afdo-vpt-earlyinline.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Profile-driven cases are sensitive to profiling infrastructure, sample annotation availability, and dump naming conventions. Any scan over tree, IPA, RTL, or assembler dumps is brittle against pass renaming and harmless formatting churn. Builtin folding or lowering is central, so front-end or middle-end refactors can change the exact form the test expects. The main risk is optimizer drift in feedback-directed decisions such as inlining, indirect-call promotion, value profiling, or cold/hot partitioning.

## Test/build signals
Build/test signal summary: 38 source lines, 947 bytes, 1 `dg-options` marker(s), 1 `dg-require-profiling` marker(s), 4 `dg-final` marker(s), builtin coverage, artifact scan coverage, profile-optimization coverage.
