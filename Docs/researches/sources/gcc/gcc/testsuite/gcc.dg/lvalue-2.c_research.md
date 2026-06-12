# Research: sources/gcc/gcc/testsuite/gcc.dg/lvalue-2.c

## Purpose
This testcase is compiled to probe GCC behavior around `lvalue-2.c`. It captures a front-end parsing or semantic corner case rather than implementing meaningful application logic. Pass/fail is determined by DejaGnu harness checks embedded in comments, not by user-facing program output alone.

## Important APIs/Data Structures
- top-level declaration `int a, b;`
- top-level declaration `const int c;`
- top-level declaration `const struct { int x; } d;`
- top-level declaration `struct { const int x; } e;`
- top-level declaration `const int *f;`

## Control Flow
- Compilation itself is the endpoint for the scenario: success comes from producing the expected diagnostic outcome instead of running a substantial workload.

## Dependencies
- Harness mode comes from `{ dg-do compile }`, which determines whether GCC only compiles, links, or runs the testcase.
- Compiler behavior is steered by `{ dg-options "" }`, which enables the pass, dump stream, or target mode under test.
- Harness directive `{ dg-error "lvalue required as left operand of assignment" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "lvalue required as increment operand" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "lvalue required as decrement operand" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "lvalue required as unary '&' operand" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "assignment of read-only variable 'c'" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "assignment of member 'x' in read-only object" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "assignment of read-only member 'x'" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "assignment of read-only location" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "increment of read-only variable 'c'" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "increment of member 'x' in read-only object" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "increment of read-only member 'x'" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "increment of read-only location" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "decrement of read-only variable 'c'" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "decrement of member 'x' in read-only object" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "decrement of read-only member 'x'" }` adds target gating, final scan checks, or required features.
- Harness directive `{ dg-error "decrement of read-only location" }` adds target gating, final scan checks, or required features.

## Integration Points
- Its main integration point is the GCC testsuite harness invocation for this file.

## Risks
- Diagnostic tests are brittle with respect to wording, location, and pedantic-mode changes even when the underlying semantic rule stays the same.
- GCC-specific attributes or extensions are part of the mechanism, which intentionally reduces portability and raises maintenance coupling to GCC internals.

## Test/Build Signals
- Primary mode signal: `{ dg-do compile }`.
- Build configuration signal: `{ dg-options "" }`.
- Diagnostic expectations are embedded inline: `{ dg-error "lvalue required as left operand of assignment" }`; `{ dg-error "lvalue required as increment operand" }`; `{ dg-error "lvalue required as increment operand" }`; `{ dg-error "lvalue required as decrement operand" }`; `{ dg-error "lvalue required as decrement operand" }`; `{ dg-error "lvalue required as unary '&' operand" }`; `{ dg-error "assignment of read-only variable 'c'" }`; `{ dg-error "assignment of member 'x' in read-only object" }`.
