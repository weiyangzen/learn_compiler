# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/extract-vsx.c

## Purpose
- Verifies element extraction and array-style indexing for the VSX-only vector types `vector long long` and `vector double`.
- The test ensures the newer 64-bit lane types behave consistently for both builtin extraction and direct subscript access.

## Important APIs and Data Structures
- Important data structures are `vector long long vl` and `vector double vd`.
- The key APIs are `vec_extract` and the `[]` operator on VSX vectors.

## Control Flow
- `test()` initializes two-lane vectors, extracts one lane with `vec_extract`, then rechecks the same data with direct indexing.
- Each observation is validated independently with `check()` so a failure can be associated with the access form that regressed.

## Dependencies
- Includes `harness.h`, which supplies `check()` and a generated `main()` wrapper around `test()`.

## Integration Points
- This file integrates with VSX enablement in `<altivec.h>` and the compiler's support for 64-bit vector lane indexing.
- It is the VSX extension of the more traditional VMX extraction coverage in `extract.c`.

## Risks
- Coverage is limited to one integer and one floating vector type and only a couple of lane positions.
- The test is skipped on Darwin and requires the `powerpc_vsx` effective target, so it is platform-filtered by design.

## Test and Build Signals
- `harness.h` supplies `main()` and `check()`, so a clean run is defined by zero `fail ...` prints and no final `abort()`.
- Testsuite directives compile this source with `-mvsx` under AltiVec mode and skip unsupported targets.
- The test is gated on VSX-capable targets and is intended to run with `-mvsx` enabled.
