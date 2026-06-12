# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/insert-vsx.c

## Purpose
- Tests VSX `vec_insert` support for 64-bit integer and double vector lanes.
- The regression focus is insertion semantics for the wider VSX-only vector element types.

## Important APIs and Data Structures
- Helper predicates `vec_long_long_eq` and `vec_dbl_eq` compare two-lane vectors element by element.
- The main API is `vec_insert`, used with `vector long long` and `vector double`.

## Control Flow
- `test()` builds input vectors, inserts a new first or second lane, constructs the expected outputs, and compares both results with dedicated helper predicates.
- The file keeps integer and floating-point cases separate so mismatches can be localized by label.

## Dependencies
- Includes `harness.h`, which supplies `check()` and a generated `main()` wrapper around `test()`.

## Integration Points
- This integrates with VSX enablement, lane insertion lowering, and direct lane indexing inside helper comparators.
- It is the VSX extension of the broader VMX element-family coverage in `insert.c`.

## Risks
- Only one insertion index is tested for each type.
- Targets without VSX or on Darwin are excluded by testsuite directives, so portability is intentionally limited.

## Test and Build Signals
- `harness.h` supplies `main()` and `check()`, so a clean run is defined by zero `fail ...` prints and no final `abort()`.
- Directives require `powerpc_vsx` and compile with `-mvsx` alongside AltiVec support.
- The test is gated on VSX-capable targets and is intended to run with `-mvsx` enabled.
