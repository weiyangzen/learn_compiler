# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-prof/crossmodule-indircall-1a.c

## Purpose
This file is a GCC testsuite profile-guided optimization regression for `crossmodule-indircall-1a.c`. It relies on the default `gcc.dg` harness behavior plus any inline `dg-*` directives present in the file. It focuses on feedback-driven optimization decisions such as AFDO annotation, value profiling, indirect-call promotion, cloning, peeling, or block layout, usually validated through dump scans. The visible entrypoints or helper routines are abort, sub, add2, sub2, nothing, void.

## Important APIs/data structures
- Functions declared or defined in the file: abort, sub, add2, sub2, nothing, void.
- `extern` contracts relied on from the harness, libc, or companion translation units: a.
- File-scope objects or declaration anchors: a, constval2.
- GCC attributes that materially shape the testcase: externally_visible.
- GCC builtins referenced directly: __builtin_constant_p.

## Control flow
Execution pressure flows through abort, sub, add2, sub2, nothing, void. Visible statement structure includes 2 `if`, 1 `for`, 1 `return`. Wrong-code manifestations generally terminate through `abort`, turning mismatches into immediate runtime failures.

## Dependencies
Builtin semantics matter for __builtin_constant_p. Attribute parsing and propagation matter via externally_visible. The file expects companion definitions from the harness, runtime, or libc for a. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
The path `sources/gcc/gcc/testsuite/gcc.dg/tree-prof/crossmodule-indircall-1a.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Builtin folding or lowering is central, so front-end or middle-end refactors can change the exact form the test expects. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is optimizer drift in feedback-directed decisions such as inlining, indirect-call promotion, value profiling, or cold/hot partitioning.

## Test/build signals
Build/test signal summary: 56 source lines, 893 bytes, builtin coverage, attribute coverage, profile-optimization coverage.
