# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls-vlmax/shuffle-slideup-2.c

## Purpose
This compile-only RVV autovectorization test drives vlmax shuffle permutations that should lower cleanly to `vslideup`. It builds masks where the preserved prefix comes from the shifted second-source basis before the first source is inserted underneath it.

## Important APIs/Data Structures
- Local `MASK*` macros describe prefix, middle, and suffix lane regions for each vector length.
- The included `shuffle-slideup-perm.h` file supplies the actual permutation catalogue.
- The test relies on external `SERIES_*`, `TEST_*`, and `PERMUTE*` helpers from the shuffle support headers.

## Control Flow
The file expands `MASK*` macros into many generated shuffle functions via the included permutation header, then relies on final assembly scans to prove that the backend used `vslideup` and avoided `vslidedown`, `vrgather`, and `vmerge`.

## Dependencies
- Includes "shuffle-slideup-perm.h".
- Uses RV32/RV64 RVV compile directives with `-mrvv-max-lmul=m8` and overflow-warning suppression.
- Requires DejaGnu assembler scanning support.

## Integration Points
The generated cases stress GCC RVV shuffle lowering in the vlmax autovec path, acting as a regression barrier for slide-up pattern selection across multiple lane counts.

## Risks
- The test is tightly coupled to exact instruction selection and can fail after benign backend rewrites.
- Coverage for the actual generated functions is implicit in macro expansions rather than explicit source bodies.
- No runtime oracle exists here; semantic confidence comes from code-shape matching only.

## Test/Build Signals
- `/* { dg-do compile { target { ! riscv_abi_e } } } */`
- `/* { dg-options "-O3 -march=rv64gcv -mrvv-max-lmul=m8 -Wno-overflow" { target { rv64 } } } */`
- `/* { dg-options "-O3 -march=rv32gcv -mrvv-max-lmul=m8 -Wno-overflow" { target { rv32 } } } */`
- `/* { dg-final { scan-assembler-times "vslideup" 490 } } */`
- `/* { dg-final { scan-assembler-not "vslidedown" } } */`
- `/* { dg-final { scan-assembler-not "vrgather" } } */`
- `/* { dg-final { scan-assembler-not "vmerge" } } */`
