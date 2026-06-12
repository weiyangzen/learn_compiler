# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cmp/vcond-4.c

## Purpose
This is a compile-focused RVV autovectorization test for vector conditional select lowering. It feeds a specific loop idiom to GCC under RISC-V vector options and uses scan directives on assembler or tree dumps to confirm the intended lowering path.

## Important APIs/Data Structures
Macros: b_and, b_orr, b_xor, b_nand, b_nor, b_xnor, b_andnot, b_ornot. Primary scalar types covered: int, float, double.

## Control Flow
The file relies on macro expansion through b_and, b_orr, b_xor, b_nand and sibling helpers to stamp out related kernels or harness fragments. It contains 1 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: stdint-gcc.h. Relevant DejaGnu options: { dg-additional-options "-march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model" }

## Integration Points
Listed consumers include sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cmp/vcond_run-4.c. It integrates as a compile-only GCC testsuite case whose external contract is the emitted RVV opcode mix or optimized dump markers.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct. Predicated lowering must preserve inactive lanes correctly; an opcode scan alone may miss merge-mask regressions unless the runtime companion still passes.

## Test/Build Signals
DejaGnu directives: { dg-do compile }; { dg-additional-options "-march=rv32gcv -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model" }; { dg-final { scan-assembler-times {\tvmand\.mm} 2 } }; { dg-final { scan-assembler-times {\tvmor\.mm} 2 } } Key build/test checks: { dg-final { scan-assembler-times {\tvmand\.mm} 2 } } | { dg-final { scan-assembler-times {\tvmor\.mm} 2 } } | { dg-final { scan-assembler-times {\tvmxor\.mm} 2 } } | { dg-final { scan-assembler-times {\tvmnot\.m} 4 } } | { dg-final { scan-assembler-times {\tvmxnor\.mm} 2 } } | { dg-final { scan-assembler-times {\tvmandn\.mm} 4 } }
