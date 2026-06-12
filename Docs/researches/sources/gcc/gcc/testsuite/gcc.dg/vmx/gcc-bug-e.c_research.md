# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/gcc-bug-e.c

## Purpose
- Checks parameter passing and local struct layout for a scalar-heavy aggregate that ends with a `vector float` member.
- The bug class is ABI mishandling of structs that carry both ordinary scalars and VMX vectors.

## Important APIs and Data Structures
- Type `n_a` contains `signed char`, `short`, `int`, `double`, and `vector float` fields.
- `initn_a` writes every field into a local `n_a i` and validates the results with `check()` and `vec_all_eq`.

## Control Flow
- `test()` calls `initn_a` with concrete scalar literals and a vector literal.
- Inside `initn_a`, the fields are copied one by one into a local struct before being validated, which checks both parameter delivery and in-memory field assignment.

## Dependencies
- Includes `harness.h`, which supplies `check()` and a generated `main()` wrapper around `test()`.

## Integration Points
- This integrates with `harness.h` and with struct layout and copy rules for aggregates containing a VMX member.
- It is the runtime-verified analog of compile-only aggregate regressions like `gcc-bug-1.c` and `gcc-bug-8.c`.

## Risks
- Only one aggregate shape and one concrete value set are covered.
- The unused static `x` object documents padding context but is not directly validated.

## Test and Build Signals
- `harness.h` supplies `main()` and `check()`, so a clean run is defined by zero `fail ...` prints and no final `abort()`.
- The checks identify each field separately, which is useful for diagnosing whether the scalar or vector part of the struct regressed.
