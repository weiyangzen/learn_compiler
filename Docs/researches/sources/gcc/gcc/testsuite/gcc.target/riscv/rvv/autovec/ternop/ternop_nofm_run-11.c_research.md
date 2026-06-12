# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/ternop/ternop_nofm_run-11.c

## Purpose
This file reuses the runtime oracle for ternary-op variant 11 without `-ffast-math`. It exists to prove that the non-fused build still computes the same scalar semantics.

## Important APIs/Data Structures
It defines no new loop bodies or helpers. The only local API choice is the include of `ternop_run-11.c`, which already contains the full runtime harness for variant 11.

## Control Flow
No new control flow is introduced locally. The included runtime wrapper still allocates arrays, initializes them across several trip counts, invokes `ternop_<TYPE>`, and checks the exact expected scalar formula lane by lane.

## Dependencies
Its only local dependency is `ternop_run-11.c`. The DejaGNU options keep scalable RVV enabled but intentionally drop `-ffast-math` to change codegen policy without changing semantics.

## Integration Points
This wrapper is the runtime partner of the `ternop_nofm-*` compile tests. Together they verify that removing fused-math assumptions still preserves numerical behavior and exercises the intended vectorizer path.

## Risks
Because it inherits its full oracle from another file, local risk is configuration drift. Any semantic change in the included runtime wrapper immediately changes the contract here too.

## Test/Build Signals
The important signals are `dg-do run { target { riscv_v`, `-mrvv-vector-bits=scalable`.
