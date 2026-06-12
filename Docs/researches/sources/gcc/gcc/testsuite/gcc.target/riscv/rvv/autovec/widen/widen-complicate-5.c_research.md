# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/widen/widen-complicate-5.c
## Purpose
This file is a compile-only stress test that repeats several widening operations per loop body to verify instruction selection under denser dependence patterns. The scalar loop bodies are written directly in this file through macros, and DejaGNU verifies the resulting assembly patterns rather than runtime results.

## Important APIs/Data Structures
The core generated function signature comes from `__attribute__ ((noipa)) void vwadd_##TYPE1_##TYPE2 (                         \`. `TEST_TYPE` and `TEST_ALL` are the primary compile-time APIs: `TEST_TYPE` emits one loop kernel, and `TEST_ALL` expands it across the type matrix encoded in the file. Expected code-generation markers include `/* { dg-final { scan-assembler-times {\tvwmacc\.vv} 12 } } */`, `/* { dg-final { scan-assembler-times {\tvwmaccu\.vv} 12 } } */`, `/* { dg-final { scan-assembler-times {\tvfwmacc\.vv} 8 } } */`.

## Control Flow
Each generated loop walks `i` from `0` to `n - 1`, performs explicit casts from narrow operands to wide result type, and stores or accumulates the widened expression into destination arrays. The loop body performs multiple independent widening expressions per iteration, which increases pressure on vector pattern recognition and scheduling. After compilation, DejaGNU checks the final assembly for the expected RVV widening instruction mnemonics and counts. There is no in-file `main`; success depends entirely on code generation matching the scan directives.

## Dependencies
The DejaGNU driver line is `/* { dg-do compile } */`. Key test options or gating are carried by `/* { dg-additional-options "-march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -ffast-math -fno-vect-cost-model" } */`. Source-level dependencies are the included headers `<stdint-gcc.h>`. The only direct include in these compile-only widen tests is `<stdint-gcc.h>`, so almost all variation comes from in-file macros and the target options in the DejaGNU directives.

## Integration Points
These files belong to the `autovec/widen` instruction-selection matrix, where each numbered source corresponds to a different widening arithmetic or multiply-accumulate form. Run variants with matching base names in the same directory provide semantic checking for some of these compile-only patterns, while this file focuses on whether the compiler chooses the intended RVV instruction family.

## Risks
Hard-coded assembler counts are brittle under backend changes that preserve semantics but alter the emitted instruction mix or textual assembly form. Because the tests are macro-generated across many type combinations, a single source edit can amplify into multiple unexpected scan failures. Files that include floating widening cases also depend on `-ffast-math` or floating reduction assumptions, so numerically conservative backend changes may alter vectorization behavior.

## Test/Build Signals
`/* { dg-do compile } */` marks the file as compile-only. `/* { dg-additional-options "-march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -ffast-math -fno-vect-cost-model" } */` fixes the architecture, ABI, and vectorizer settings for this instruction-selection check. Passing requires all assembler scan directives to match the expected RVV mnemonics and counts.
