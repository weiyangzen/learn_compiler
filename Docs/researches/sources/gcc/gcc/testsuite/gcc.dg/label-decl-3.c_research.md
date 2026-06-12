# Research: sources/gcc/gcc/testsuite/gcc.dg/label-decl-3.c

## Purpose
This testcase is compiled to probe GCC behavior around `label-decl-3.c`. It captures a front-end parsing or semantic corner case rather than implementing meaningful application logic. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- top-level declaration `typedef int b;`

## Control Flow
- Explicit labels and `goto` edges are used, so the testcase depends on non-structured control flow remaining analyzable.
- Compilation itself is the endpoint for the scenario: success comes from producing the expected diagnostic outcome instead of running a substantial workload.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-pedantic-errors" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-error "ISO C forbids label declarations" "label decls" { target *-*-* } .-1 }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "label 'd' used but not defined" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "label 'c' used but not defined" }` adds target gating, final scan checks, or required features.

## Integration Points
- Its main integration point is the GCC testsuite harness invocation for this file.

## Risks
- Diagnostic tests are brittle with respect to wording, location, and pedantic-mode changes even when the underlying semantic rule stays the same.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-pedantic-errors" }`.
- Diagnostic expectations are embedded inline: `{ dg-error "ISO C forbids label declarations" "label decls" { target *-*-* } .-1 }`; `{ dg-error "label 'd' used but not defined" }`; `{ dg-error "label 'c' used but not defined" }`.
