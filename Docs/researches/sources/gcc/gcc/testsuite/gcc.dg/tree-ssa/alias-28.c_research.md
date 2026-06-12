# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/alias-28.c

## Purpose
This file is a GCC testsuite SSA or middle-end optimization regression for `alias-28.c`. DejaGnu treats it as a `run` testcase, with the contract encoded in inline `dg-*` directives. It focuses on SSA-based simplification, alias reasoning, propagation, or canonicalization, typically by reducing one optimizer bug to a compact reproducer. The visible entrypoints or helper routines are abort, __link_error, malloc, foo, main. Scenario-shaping compiler options include -O3.

## Important APIs/data structures
- Functions declared or defined in the file: abort, __link_error, malloc, foo, main.
- `extern` contracts relied on from the harness, libc, or companion translation units: abort, __link_error, malloc.
- GCC attributes that materially shape the testcase: noinline,noclone.

## Control flow
Execution pressure flows through abort, __link_error, malloc, foo, main. Visible statement structure includes 2 `if`, 2 `return`. Wrong-code manifestations generally terminate through `abort`, turning mismatches into immediate runtime failures. `main` serves as the harness entrypoint that seeds inputs, invokes the reduced reproducer, and leaves result checking to direct comparisons or dump expectations.

## Dependencies
Attribute parsing and propagation matter via noinline,noclone. The file expects companion definitions from the harness, runtime, or libc for abort, __link_error, malloc. Compiler configuration dependencies are selected with -O3. Otherwise the file is self-contained and depends mainly on the standard `gcc.dg` harness plus the specific passes or diagnostics that its source pattern targets.

## Integration points
`dg-do` contributes run. `dg-options` contributes -O3. The path `sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/alias-28.c` participates through the standard `gcc.dg` harness, which compiles or runs it according to these directives.

## Risks
Attribute semantics are part of the contract, making the testcase sensitive to parser or propagation changes. The main risk is that a compact reduced reproducer stops matching the optimizer phase ordering or canonical form it was written against.

## Test/build signals
Build/test signal summary: 27 source lines, 418 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), attribute coverage, SSA optimization coverage.
