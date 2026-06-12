# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/ld-vsx.c

## Purpose
- Checks aligned `vec_ld` loads for VSX `vector unsigned long long` and `vector double` values.
- The file extends the classic VMX load coverage to 64-bit lane types.

## Important APIs and Data Structures
- Static aligned arrays `svul[2]` and `svd[2]` hold the source data.
- Helper `init()` fills those arrays and `test()` loads them with `vec_ld` into VSX vectors for element-by-element comparison.

## Control Flow
- Initialization writes predictable lane values, then `test()` performs two aligned vector loads at offset `0`.
- A scalar loop checks each loaded lane against the expected two-element vectors `evul` and `evd`.

## Dependencies
- Includes `harness.h`, which supplies `check()` and a generated `main()` wrapper around `test()`.

## Integration Points
- This source integrates with `vec_ld` overload resolution for 64-bit lanes and VSX code generation.
- It is the VSX counterpart to the wider family coverage in `ld.c`.

## Risks
- Only aligned zero-offset loads are tested, so unaligned or nonzero-offset cases rely on other sources.
- Darwin targets are skipped and VSX support is required.

## Test and Build Signals
- `harness.h` supplies `main()` and `check()`, so a clean run is defined by zero `fail ...` prints and no final `abort()`.
- Directives require `powerpc_vsx` and compile with `-mvsx` enabled.
- The test is gated on VSX-capable targets and is intended to run with `-mvsx` enabled.
