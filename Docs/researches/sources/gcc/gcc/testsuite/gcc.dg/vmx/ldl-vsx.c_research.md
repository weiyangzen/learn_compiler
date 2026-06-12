# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/ldl-vsx.c

## Purpose
- Verifies `vec_ldl` for VSX `vector unsigned long long` and `vector double` values on aligned storage.
- It checks that the left-load form behaves predictably for the 64-bit lane VSX types.

## Important APIs and Data Structures
- Aligned arrays `svul` and `svd` are filled by `init()` and consumed by `test()` via `vec_ldl`.
- The loaded vectors are compared element by element against expected two-lane vectors.

## Control Flow
- After deterministic initialization, `test()` performs zero-offset `vec_ldl` loads and loops over both lanes to validate them.
- This keeps the structure parallel to `ld-vsx.c`, differing only in the builtin under test.

## Dependencies
- Includes `harness.h`, which supplies `check()` and a generated `main()` wrapper around `test()`.

## Integration Points
- This source integrates with VSX left-load lowering and complements both `ld-vsx.c` and the broader VMX `ldl.c` coverage.
- It helps separate regressions in load form from regressions in lane width.

## Risks
- Only aligned zero-offset left loads are exercised.
- Unsupported targets are skipped by directive, so the file intentionally has a narrow platform envelope.

## Test and Build Signals
- `harness.h` supplies `main()` and `check()`, so a clean run is defined by zero `fail ...` prints and no final `abort()`.
- Testsuite directives require `powerpc_vsx` and `-mvsx`.
- The test is gated on VSX-capable targets and is intended to run with `-mvsx` enabled.
