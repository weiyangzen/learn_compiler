# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-prof/clone-test.c

## Purpose
This file is a GCC testsuite profile-guided optimization regression for `clone-test.c`. It relies on the default `gcc.dg` harness behavior plus any inline `dg-*` directives present in the file. It focuses on feedback-driven optimization decisions such as AFDO annotation, value profiling, indirect-call promotion, cloning, peeling, or block layout, usually validated through dump scans. The visible entrypoints or helper routines are test2, test3, test1, main. Scenario-shaping compiler options include -O3 -fno-early-inlining -fdump-ipa-afdo-all.

## Important APIs/data structures
- Functions declared or defined in the file: test2, test3, test1, main.
- Macro fixtures or symbolic constants: N.
- Struct types carrying optimizer-visible layout: list.
- File-scope objects or declaration anchors: N.
- GCC attributes that materially shape the testcase: used, noinline.

## Control flow
Execution pressure flows through test2, test3, test1, main. Visible statement structure includes 2 `if`, 2 `for`, 1 `return`. `main` serves as the harness entrypoint that seeds inputs, invokes the reduced reproducer, and leaves result checking to direct comparisons or dump expectations. Post-compile validation also inspects emitted artifacts with patterns such as Annotating BB profile of test1, Annotating BB profile of test2, Annotating BB profile of test3, Annotating BB profile of inner.

## Dependencies
Attribute parsing and propagation matter via used, noinline. Profile data availability is required through -fauto-profile. Compiler configuration dependencies are selected with -O3 -fno-early-inlining -fdump-ipa-afdo-all. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-options` contributes -O3 -fno-early-inlining -fdump-ipa-afdo-all. `dg-require-profiling` contributes -fauto-profile. `dg-final` appears 4 time(s) to gate the target or validate the final artifact. Artifact checks scan for patterns such as Annotating BB profile of test1, Annotating BB profile of test2, Annotating BB profile of test3, Annotating BB profile of inner. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-prof/clone-test.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Profile-driven cases are sensitive to profiling infrastructure, sample annotation availability, and dump naming conventions. Any scan over tree, IPA, RTL, or assembler dumps is brittle against pass renaming and harmless formatting churn. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is optimizer drift in feedback-directed decisions such as inlining, indirect-call promotion, value profiling, or cold/hot partitioning.

## Test/build signals
Build/test signal summary: 63 source lines, 1229 bytes, 1 `dg-options` marker(s), 1 `dg-require-profiling` marker(s), 4 `dg-final` marker(s), attribute coverage, artifact scan coverage, profile-optimization coverage.
