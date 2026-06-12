# Research: sources/gcc/gcc/testsuite/jit.dg/test-operator-overloading.cc
## Purpose
Exercises the C++ bindings with operator overloading enabled, rebuilding the quadratic-solver example using overloaded arithmetic and comparison operators rather than the C API directly.

## Important APIs/Data Structures
Uses wrapper types from `libgccjit++.h` inside `quadratic_test`: `gccjit::context`, `type`, `field`, `function`, `block`, `lvalue`, and `rvalue`. Important helpers are `make_types`, `make_sqrt`, `make_calc_discriminant`, and `make_test_quadratic`, plus overloaded operators like `*`, `-`, `/`, unary minus, and callable `function` objects.

## Control Flow
`create_code` initializes the test-case object and delegates construction to helper functions. The generated code assigns fields into a local `quadratic` struct, calls `calc_discriminant`, branches on positive/zero/negative discriminant, optionally calls imported `sqrt`, writes roots via pointer parameters, and returns `2`, `1`, or `0`. `verify_code` executes the resulting solver on three representative equations.

## Dependencies
Depends on `libgccjit++.h`, `harness.h`, and `sstream` for debug string checks.

## Integration Points
This file is a C++-binding integration test, especially for operator-overloaded expression trees, debug-string generation, block APIs, and host lookup of generated symbols.

## Risks
The “magical” overloaded syntax can hide incorrect expression typing or precedence bugs in the binding layer. The test also relies on wrapper methods preserving the same semantics as the C API.

## Test/Build Signals
Signals include runtime solution checks for the generated solver and several `CHECK_STRING_VALUE` assertions on debug strings for fields, blocks, and intermediate expressions.
