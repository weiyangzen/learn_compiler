# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-evenodd.c

## Purpose
This compile-only test checks even-lane and odd-lane extraction from two concatenated vectors. It validates that GCC lowers these selection patterns using a particular RVV sequence involving `vslideup`, `vcompress`, and `vnsrl`.

## Important APIs/Data Structures
The file includes `perm.h` and defines recursive even-index masks `MASKE_*` and odd-index masks `MASKO_*`. It generates `permute1_TYPE` and `permute2_TYPE` functions for 24 vector types spanning integers and floating-point scalars.

## Control Flow
Each generated function performs a constant `__builtin_shufflevector` from `values1` and `values2` and stores the result. The file ends with assembler-count checks: 48 `vslideup`, 84 `vcompress`, and 12 `vnsrl`.

## Dependencies
It depends on `perm.h`, GCC's vector shuffle builtin, and RV64GCV compilation with `-mrvv-max-lmul=m8`. `noipa` is used to preserve generated helpers for assembly inspection.

## Integration Points
This file is the codegen half of the even/odd shuffle pair, with `shuffle-evenodd-run.c` supplying value-level validation. It targets a backend optimization path that prefers slide/compress machinery over a pure gather implementation for this mask family.

## Risks
The exact instruction mix is highly policy-specific and therefore brittle across backend refactors. Only masks that select all evens or all odds are covered.

## Test/Build Signals
Compilation passes when the expected counts for `vslideup`, `vcompress`, and `vnsrl` appear in the generated assembly. No runtime execution occurs here.
