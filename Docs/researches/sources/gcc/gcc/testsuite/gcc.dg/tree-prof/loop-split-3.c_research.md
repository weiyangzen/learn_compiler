# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-prof/loop-split-3.c

## Purpose
This file is a GCC testsuite profile-guided optimization regression for `loop-split-3.c`. It relies on the default `gcc.dg` harness behavior plus any inline `dg-*` directives present in the file. It focuses on feedback-driven optimization decisions such as AFDO annotation, value profiling, indirect-call promotion, cloning, peeling, or block layout, usually validated through dump scans. The visible entrypoints or helper routines are do_something, do_something2, test1, main. Scenario-shaping compiler options include -O3 -fdump-tree-lsplit-details-blocks -fdump-tree-optimized-details-blocks.

## Important APIs/data structures
- Functions declared or defined in the file: do_something, do_something2, test1, main.
- File-scope objects or declaration anchors: M, a.
- GCC attributes that materially shape the testcase: noinline,noipa.

## Control flow
Execution pressure flows through do_something, do_something2, test1, main. Visible statement structure includes 3 `if`, 3 `for`, 2 `return`. `main` serves as the harness entrypoint that seeds inputs, invokes the reduced reproducer, and leaves result checking to direct comparisons or dump expectations. Post-compile validation also inspects emitted artifacts with patterns such as Loop split, Invalid sum.

## Dependencies
Attribute parsing and propagation matter via noinline,noipa. Compiler configuration dependencies are selected with -O3 -fdump-tree-lsplit-details-blocks -fdump-tree-optimized-details-blocks. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-options` contributes -O3 -fdump-tree-lsplit-details-blocks -fdump-tree-optimized-details-blocks. `dg-final` appears 3 time(s) to gate the target or validate the final artifact. Artifact checks scan for patterns such as Loop split, Invalid sum. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-prof/loop-split-3.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Any scan over tree, IPA, RTL, or assembler dumps is brittle against pass renaming and harmless formatting churn. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is optimizer drift in feedback-directed decisions such as inlining, indirect-call promotion, value profiling, or cold/hot partitioning.

## Test/build signals
Build/test signal summary: 41 source lines, 846 bytes, 1 `dg-options` marker(s), 3 `dg-final` marker(s), attribute coverage, artifact scan coverage, profile-optimization coverage.
