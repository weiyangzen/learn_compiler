# Research: sources/gcc/gcc/testsuite/jit.dg/test-quadratic.cc
## Purpose
Recreates the quadratic-solver coverage of `test-quadratic.c` using the C++ bindings instead of the plain C API.

## Important APIs/Data Structures
Uses `quadratic_test` with `gccjit::context`, wrapper `type`, `field`, `function`, `block`, `lvalue`, and `rvalue` objects. Helper builders mirror the C version: `make_types`, `make_sqrt`, `make_calc_discriminant`, and `make_test_quadratic`.

## Control Flow
`create_code` populates the test-case object, builds the struct and imported `sqrt`, emits helper `calc_discriminant`, and emits `test_quadratic` with blocks for positive, nonpositive, zero, and negative discriminant cases. `verify_code` resolves the exported solver and checks the same three representative equations as the C version.

## Dependencies
Depends on `libgccjit++.h`, `harness.h`, and `sstream` for debug-string-related checks.

## Integration Points
This is the canonical C++ binding counterpart to the C quadratic test, validating that wrapper APIs preserve semantics for field access, calls, arithmetic, and block control flow.

## Risks
Any mismatch between the wrapper layer and the underlying C API can show up here, especially around overloaded helper methods and temporary wrapper lifetimes.

## Test/Build Signals
Signals are runtime correctness of the generated solver and wrapper-level debug-string checks embedded in helper creation.
