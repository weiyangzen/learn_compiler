# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-prof/peel-2.c

## Purpose
This file is a GCC testsuite profile-guided optimization regression for `peel-2.c`. It relies on the default `gcc.dg` harness behavior plus any inline `dg-*` directives present in the file. It focuses on feedback-driven optimization decisions such as AFDO annotation, value profiling, indirect-call promotion, cloning, peeling, or block layout, usually validated through dump scans. The visible entrypoints or helper routines are main. Scenario-shaping compiler options include -O3 -fdump-tree-cunroll-details -fno-unroll-loops -fpeel-loops -fdump-tree-ch2-details-blocks -fno-tree-loop-distribute-patterns.

## Important APIs/data structures
- Functions declared or defined in the file: main.
- File-scope objects or declaration anchors: a, n, zeroc.

## Control flow
Execution pressure flows through main. Visible statement structure includes 2 `for`, 1 `return`. `main` serves as the harness entrypoint that seeds inputs, invokes the reduced reproducer, and leaves result checking to direct comparisons or dump expectations. Post-compile validation also inspects emitted artifacts with patterns such as Peeled loop 2, 1 times, Peeled likely exits: likely decreased number of iterations of loop 1, Peeled all exits: decreased number of iterations of loop 2, Invalid sum.

## Dependencies
Compiler configuration dependencies are selected with -O3 -fdump-tree-cunroll-details -fno-unroll-loops -fpeel-loops -fdump-tree-ch2-details-blocks -fno-tree-loop-distribute-patterns. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-options` contributes -O3 -fdump-tree-cunroll-details -fno-unroll-loops -fpeel-loops -fdump-tree-ch2-details-blocks -fno-tree-loop-distribute-patterns. `dg-final` appears 4 time(s) to gate the target or validate the final artifact. Artifact checks scan for patterns such as Peeled loop 2, 1 times, Peeled likely exits: likely decreased number of iterations of loop 1, Peeled all exits: decreased number of iterations of loop 2, Invalid sum. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-prof/peel-2.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Any scan over tree, IPA, RTL, or assembler dumps is brittle against pass renaming and harmless formatting churn. The main risk is optimizer drift in feedback-directed decisions such as inlining, indirect-call promotion, value profiling, or cold/hot partitioning.

## Test/build signals
Build/test signal summary: 21 source lines, 720 bytes, 1 `dg-options` marker(s), 4 `dg-final` marker(s), artifact scan coverage, profile-optimization coverage.
