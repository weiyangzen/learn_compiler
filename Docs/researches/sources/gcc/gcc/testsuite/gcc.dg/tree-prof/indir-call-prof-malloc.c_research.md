# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-prof/indir-call-prof-malloc.c

## Purpose
This file is a GCC testsuite profile-guided optimization regression for `indir-call-prof-malloc.c`. It relies on the default `gcc.dg` harness behavior plus any inline `dg-*` directives present in the file. It focuses on feedback-driven optimization decisions such as AFDO annotation, value profiling, indirect-call promotion, cloning, peeling, or block layout, usually validated through dump scans. The visible entrypoints or helper routines are report1, report2, malloc, calloc, main. Scenario-shaping compiler options include -O2 -ldl -fprofile-correction.

## Important APIs/data structures
- Functions declared or defined in the file: report1, report2, malloc, calloc, main.
- Macro fixtures or symbolic constants: _GNU_SOURCE.
- File-scope objects or declaration anchors: global, global2, report2, ptr.
- GCC builtins referenced directly: __builtin_memset.

## Control flow
Execution pressure flows through report1, report2, malloc, calloc, main. Visible statement structure includes 1 `if`, 3 `return`. `main` serves as the harness entrypoint that seeds inputs, invokes the reduced reproducer, and leaves result checking to direct comparisons or dump expectations.

## Dependencies
Direct header dependencies: <stdio.h>, <stdint.h>, <dlfcn.h>. Builtin semantics matter for __builtin_memset. Compiler configuration dependencies are selected with -O2 -ldl -fprofile-correction. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-options` contributes -O2 -ldl -fprofile-correction. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-prof/indir-call-prof-malloc.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Builtin folding or lowering is central, so front-end or middle-end refactors can change the exact form the test expects. The main risk is optimizer drift in feedback-directed decisions such as inlining, indirect-call promotion, value profiling, or cold/hot partitioning.

## Test/build signals
Build/test signal summary: 49 source lines, 770 bytes, 1 `dg-options` marker(s), header/include coupling, builtin coverage, profile-optimization coverage.
