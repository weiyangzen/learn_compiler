# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-prof/loop-split-4.c

## Purpose
This file is a GCC testsuite profile-guided optimization regression for `loop-split-4.c`. It relies on the default `gcc.dg` harness behavior plus any inline `dg-*` directives present in the file. Top-of-file notes describe intent such as PR tree-optimization/XXXXX. It focuses on feedback-driven optimization decisions such as AFDO annotation, value profiling, indirect-call promotion, cloning, peeling, or block layout, usually validated through dump scans. The visible entrypoints or helper routines are helper, main. Scenario-shaping compiler options include -O2 -fdump-tree-lsplit-details.

## Important APIs/data structures
- Functions declared or defined in the file: helper, main.
- File-scope objects or declaration anchors: sink.
- GCC attributes that materially shape the testcase: noinline.

## Control flow
Execution pressure flows through helper, main. Visible statement structure includes 1 `if`, 3 `for`, 1 `goto`, 2 `return`. `main` serves as the harness entrypoint that seeds inputs, invokes the reduced reproducer, and leaves result checking to direct comparisons or dump expectations. Post-compile validation also inspects emitted artifacts with patterns such as Loop split, Invalid sum, Split loop: initial_true false, loop1 count \[0-9\], loop2 count 9\[0-9\], and 1 more.

## Dependencies
Attribute parsing and propagation matter via noinline. Compiler configuration dependencies are selected with -O2 -fdump-tree-lsplit-details. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-options` contributes -O2 -fdump-tree-lsplit-details. `dg-final` appears 5 time(s) to gate the target or validate the final artifact. Artifact checks scan for patterns such as Loop split, Invalid sum, Split loop: initial_true false, loop1 count \[0-9\], loop2 count 9\[0-9\], and 1 more. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-prof/loop-split-4.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Any scan over tree, IPA, RTL, or assembler dumps is brittle against pass renaming and harmless formatting churn. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is optimizer drift in feedback-directed decisions such as inlining, indirect-call promotion, value profiling, or cold/hot partitioning.

## Test/build signals
Build/test signal summary: 38 source lines, 1585 bytes, 1 `dg-options` marker(s), 5 `dg-final` marker(s), attribute coverage, artifact scan coverage, profile-optimization coverage.
