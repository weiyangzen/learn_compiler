# Research: sources/gcc/gcc/testsuite/gcc.dg/label-compound-stmt-1.c

## Purpose
This testcase is compiled to probe GCC behavior around `label-compound-stmt-1.c`. It captures a front-end parsing or semantic corner case rather than implementing meaningful application logic. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- The file exposes only the minimal declarations needed to trigger the targeted compiler behavior.

## Control Flow
- Compilation itself is the endpoint for the scenario: success comes from producing the expected diagnostic outcome instead of running a substantial workload.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "-std=c17 -pedantic-errors" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-bogus "warning" "warning in place of error" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "label|parse|syntax" "label at end of compound statement" { target *-*-* } .-1 }` adds target gating, final scan checks, or required features.

## Integration Points
- Its main integration point is the GCC testsuite harness invocation for this file.

## Risks
- Diagnostic tests are brittle with respect to wording, location, and pedantic-mode changes even when the underlying semantic rule stays the same.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "-std=c17 -pedantic-errors" }`.
- Diagnostic expectations are embedded inline: `{ dg-bogus "warning" "warning in place of error" }`; `{ dg-error "label|parse|syntax" "label at end of compound statement" { target *-*-* } .-1 }`.
