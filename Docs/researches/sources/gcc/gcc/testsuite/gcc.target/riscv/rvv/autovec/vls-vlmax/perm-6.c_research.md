# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/perm-6.c

## Purpose
This compile-only permutation test checks a cross-vector constant shuffle that always selects lane `1` from the second input vector. It verifies that the backend still lowers the effective index to immediate gather form.

## Important APIs/Data Structures
The `MASK_*` macros expand to `Y + 1`, where `Y` is the first vector's lane count, which means the selected lane lives in `values2`. `PERMUTE` generates 31 `permute_TYPE` functions using `__builtin_shufflevector`.

## Control Flow
Each generated function builds a constant cross-vector shuffle and stores the result. The assembler postcondition expects 31 occurrences of `vrgather.vi` with immediate `1`, showing that the backend normalizes the second-input selection to a per-source lane index.

## Dependencies
This file depends on `perm.h`, GCC vector builtins, and RV64GCV compile options. The `noipa` attribute is used to keep the generated functions intact for inspection.

## Integration Points
This is the compile-half companion to `perm_run-6.c`, which validates the selected values at runtime. Together they test the boundary between logical two-vector indices and the final gather index emitted by the RVV backend.

## Risks
The semantic interpretation of `Y + 1` relies on GCC's concatenated-input indexing model for `__builtin_shufflevector`. If the backend changes how it canonicalizes second-input indices, the exact assembly match may need revision even if output values remain correct.

## Test/Build Signals
The key signal is `scan-assembler-times` expecting 31 `vrgather.vi` instructions with immediate `1`. The test is compile-only.
