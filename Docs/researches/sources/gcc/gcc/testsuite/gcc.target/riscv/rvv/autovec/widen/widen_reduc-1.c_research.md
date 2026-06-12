# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/widen/widen_reduc-1.c
## Purpose
This file is a compile-only widening reduction test that sums narrow elements into a wider accumulator and checks the reduction instruction family selected by GCC. The scalar loop bodies are written directly in this file through macros, and DejaGNU verifies the resulting assembly patterns rather than runtime results.

## Important APIs/Data Structures
The core generated function signature comes from `__attribute__((noipa)) TYPE1 reduc_##TYPE1##_##TYPE2(TYPE2 *restrict a) {    \`. `TEST_TYPE` and `TEST_ALL` are the primary compile-time APIs: `TEST_TYPE` emits one loop kernel, and `TEST_ALL` expands it across the type matrix encoded in the file. Expected code-generation markers include `/* { dg-final { scan-assembler-times {\tvfwredusum\.vs} 2 } } */`, `/* { dg-final { scan-assembler-times {\tvwredsum\.vs} 3 } } */`, `/* { dg-final { scan-assembler-times {\tvwredsumu\.vs} 3 } } */`.

## Control Flow
Each generated reduction initializes a wide `sum` scalar, then performs a straight-line accumulation over a fixed element count `N` encoded in the macro expansion. After compilation, DejaGNU checks the final assembly for the expected RVV widening instruction mnemonics and counts. There is no in-file `main`; success depends entirely on code generation matching the scan directives.

## Dependencies
The DejaGNU driver line is `/* { dg-do compile } */`. Key test options or gating are carried by `/* { dg-additional-options "-march=rv64gcv_zvfh_zvl128b -mabi=lp64d -mrvv-vector-bits=zvl -mrvv-max-lmul=m2 -fno-vect-cost-model -ffast-math" } */`. Source-level dependencies are the included headers `<stdint-gcc.h>`. The only direct include in these compile-only widen tests is `<stdint-gcc.h>`, so almost all variation comes from in-file macros and the target options in the DejaGNU directives.

## Integration Points
These files connect the widening autovec subset to GCC reduction lowering, specifically the RVV widening reduction and ordered reduction instructions. Run variants with matching base names in the same directory provide semantic checking for some of these compile-only patterns, while this file focuses on whether the compiler chooses the intended RVV instruction family.

## Risks
Hard-coded assembler counts are brittle under backend changes that preserve semantics but alter the emitted instruction mix or textual assembly form. Because the tests are macro-generated across many type combinations, a single source edit can amplify into multiple unexpected scan failures. Files that include floating widening cases also depend on `-ffast-math` or floating reduction assumptions, so numerically conservative backend changes may alter vectorization behavior. Reduction vectorization is especially heuristic-sensitive, so option changes like `-mrvv-max-lmul` or `-mrvv-vector-bits` can flip the chosen pattern even when the scalar source is unchanged.

## Test/Build Signals
`/* { dg-do compile } */` marks the file as compile-only. `/* { dg-additional-options "-march=rv64gcv_zvfh_zvl128b -mabi=lp64d -mrvv-vector-bits=zvl -mrvv-max-lmul=m2 -fno-vect-cost-model -ffast-math" } */` fixes the architecture, ABI, and vectorizer settings for this instruction-selection check. Passing requires all assembler scan directives to match the expected RVV mnemonics and counts.
