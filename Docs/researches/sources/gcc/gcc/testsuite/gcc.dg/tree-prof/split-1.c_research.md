# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-prof/split-1.c

## Purpose
This file is a GCC testsuite profile-guided optimization regression for `split-1.c`. It relies on the default `gcc.dg` harness behavior plus any inline `dg-*` directives present in the file. It focuses on feedback-driven optimization decisions such as AFDO annotation, value profiling, indirect-call promotion, cloning, peeling, or block layout, usually validated through dump scans. The visible entrypoints or helper routines are sleep, foo, main. Scenario-shaping compiler options include -O2 -fsplit-stack.

## Important APIs/data structures
- Functions declared or defined in the file: sleep, foo, main.
- `extern` contracts relied on from the harness, libc, or companion translation units: sleep.
- Macro fixtures or symbolic constants: SIZE.
- File-scope objects or declaration anchors: SIZE, buf_hot, buf_cold.
- GCC attributes that materially shape the testcase: noinline.

## Control flow
Execution pressure flows through sleep, foo, main. Visible statement structure includes 1 `if`, 3 `for`, 1 `return`. `main` serves as the harness entrypoint that seeds inputs, invokes the reduced reproducer, and leaves result checking to direct comparisons or dump expectations.

## Dependencies
Attribute parsing and propagation matter via noinline. The file expects companion definitions from the harness, runtime, or libc for sleep. Target capability gating requires split_stack. Compiler configuration dependencies are selected with -O2 -fsplit-stack. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-options` contributes -O2 -fsplit-stack. `dg-require-effective-target` appears 1 time(s) to gate the target or validate the final artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-prof/split-1.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Target gating shows that architecture, ABI, runtime, or toolchain differences affect the expected result. Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is optimizer drift in feedback-directed decisions such as inlining, indirect-call promotion, value profiling, or cold/hot partitioning.

## Test/build signals
Build/test signal summary: 41 source lines, 738 bytes, 1 `dg-options` marker(s), 1 `dg-require-effective-target` marker(s), attribute coverage, profile-optimization coverage.
