# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-prof/peel-1.c

## Purpose
This file is a GCC testsuite profile-guided optimization regression for `peel-1.c`. It relies on the default `gcc.dg` harness behavior plus any inline `dg-*` directives present in the file. It focuses on feedback-driven optimization decisions such as AFDO annotation, value profiling, indirect-call promotion, cloning, peeling, or block layout, usually validated through dump scans. The visible entrypoints or helper routines are abort, t, main. Scenario-shaping compiler options include -O3 -fdump-tree-cunroll-details-blocks -fdump-tree-optimized-details-blocks -fno-unroll-loops -fpeel-loops.

## Important APIs/data structures
- Functions declared or defined in the file: abort, t, main.
- File-scope objects or declaration anchors: a.
- GCC attributes that materially shape the testcase: noinline.

## Control flow
Execution pressure flows through abort, t, main. Visible statement structure includes 1 `if`, 2 `for`, 2 `return`. Wrong-code manifestations generally terminate through `abort`, turning mismatches into immediate runtime failures. `main` serves as the harness entrypoint that seeds inputs, invokes the reduced reproducer, and leaves result checking to direct comparisons or dump expectations. Post-compile validation also inspects emitted artifacts with patterns such as Peeled loop ., 1 times, Invalid sum.

## Dependencies
Attribute parsing and propagation matter via noinline. Compiler configuration dependencies are selected with -O3 -fdump-tree-cunroll-details-blocks -fdump-tree-optimized-details-blocks -fno-unroll-loops -fpeel-loops. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-options` contributes -O3 -fdump-tree-cunroll-details-blocks -fdump-tree-optimized-details-blocks -fno-unroll-loops -fpeel-loops. `dg-final` appears 3 time(s) to gate the target or validate the final artifact. Artifact checks scan for patterns such as Peeled loop ., 1 times, Invalid sum. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-prof/peel-1.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Any scan over tree, IPA, RTL, or assembler dumps is brittle against pass renaming and harmless formatting churn. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is optimizer drift in feedback-directed decisions such as inlining, indirect-call promotion, value profiling, or cold/hot partitioning.

## Test/build signals
Build/test signal summary: 25 source lines, 583 bytes, 1 `dg-options` marker(s), 3 `dg-final` marker(s), attribute coverage, artifact scan coverage, profile-optimization coverage.
