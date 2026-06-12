# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-slide.c

## Purpose
This compile-only file exercises six families of slide-like shuffles that move windows across two concatenated vectors. It validates that GCC lowers them entirely with `vslideup` and `vslidedown`, without falling back to `vrgather` or `vmerge`.

## Important APIs/Data Structures
The file includes `perm.h`, defines long mask families `MASK1_*`, `MASK1D_*`, `MASK2U_*`, `MASK3U_*`, `MASK2D_*`, and `MASK3D_*`, and generates `permute1_TYPE` through `permute6_TYPE` for 25 vector types including `vnx128qi`. Each mask family describes a different one-lane or multi-lane upward/downward slide window across concatenated inputs.

## Control Flow
Every generated helper performs a constant `__builtin_shufflevector` with one mask family and stores the result. The final assembler checks demand 75 `vslideup`, 75 `vslidedown`, and complete absence of both `vrgather` and `vmerge`.

## Dependencies
The file depends on `perm.h`, GCC shuffle lowering, and RV64GCV compilation with `-mrvv-max-lmul=m8 -Wno-overflow`. It is gated off for `riscv_abi_e`.

## Integration Points
This source is the codegen core of the slide-shuffle tests, with `shuffle-slide-run.c` validating results at runtime. It targets a backend optimization that recognizes contiguous or near-contiguous slice movements as slides instead of gathers.

## Risks
The mask sets are large and hand-written, which makes maintenance error-prone. The strict `scan-assembler-not` rules for `vrgather` and `vmerge` mean even a valid fallback implementation would fail the test.

## Test/Build Signals
Compilation passes when the assembly shows exactly 75 `vslideup`, 75 `vslidedown`, and no `vrgather` or `vmerge`. There is no runtime path here.
