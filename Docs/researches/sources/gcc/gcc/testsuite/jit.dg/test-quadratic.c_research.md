# Research: sources/gcc/gcc/testsuite/jit.dg/test-quadratic.c
## Purpose
Builds a full quadratic-equation solver in the C libgccjit API, covering imported math calls, struct fields, control flow, and debug-string reflection.

## Important APIs/Data Structures
`struct quadratic_test` stores all shared JIT objects: numeric and pointer types, zero constant, struct fields `a`, `b`, `c`, `discriminant`, imported `sqrt`, and internal helper `calc_discriminant`. The main helpers are `make_types`, `make_sqrt`, `make_calc_discriminant`, and `make_test_quadratic`.

## Control Flow
`create_code` initializes the test-case object and invokes the helper builders. The emitted solver assigns inputs into a local `quadratic` struct, calls `calc_discriminant`, branches on positive, zero, or negative discriminant, computes roots via imported `sqrt` when needed, writes through `r1` and `r2`, and returns `2`, `1`, or `0`. `verify_code` runs three representative equations to cover all branches.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and standard memory helpers through `memset`.

## Integration Points
This is one of the richer end-to-end integration tests in the directory: it combines reflection, imported functions, aggregate locals, field access, arithmetic expression construction, and multi-block CFG generation.

## Risks
The file stresses many moving parts at once: struct layout, address-taking, helper-call linkage, floating-point arithmetic, and branch construction. It also checks a debug string for the discriminant expression, so textual IR rendering changes could matter.

## Test/Build Signals
Signals include runtime verification of two-root, one-root, and no-real-root cases, plus a `CHECK_STRING_VALUE` on the generated discriminant expression debug string.
