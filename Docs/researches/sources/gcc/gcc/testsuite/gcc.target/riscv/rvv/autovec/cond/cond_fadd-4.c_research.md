# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_fadd-4.c

## Purpose
This is a compile-focused RVV autovectorization test for predicated floating-point addition. It feeds a specific loop idiom to GCC under RISC-V vector options and uses scan directives on assembler or tree dumps to confirm the intended lowering path.

## Important APIs/Data Structures
Macros: DEF_LOOP, TEST_TYPE, TEST_ALL. Primary scalar types covered: int, _Float16, int16_t, float, int32_t, double, int64_t.

## Control Flow
The file relies on macro expansion through DEF_LOOP, TEST_TYPE, TEST_ALL to stamp out related kernels or harness fragments. It contains 1 explicit `for` loop(s), generally linear array traversals that are deliberately easy for the vectorizer to recognize. There is no standalone runtime driver here; the file succeeds by compiling to the expected internal form or machine instructions.

## Dependencies
Includes: stdint-gcc.h. Relevant DejaGnu options: { dg-additional-options "-march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model" }

## Integration Points
Listed consumers include sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/cond/cond_fadd_run-4.c. It integrates as a compile-only GCC testsuite case whose external contract is the emitted RVV opcode mix or optimized dump markers.

## Risks
The test is coupled to a specific optimization shape, so backend cleanup or naming changes can break it even when user-visible semantics remain correct. Predicated lowering must preserve inactive lanes correctly; an opcode scan alone may miss merge-mask regressions unless the runtime companion still passes.

## Test/Build Signals
DejaGnu directives: { dg-do compile }; { dg-additional-options "-march=rv32gcv_zvfh -mabi=ilp32d -mrvv-vector-bits=scalable -fno-vect-cost-model" }; { dg-final { scan-assembler-times {vfadd\.vv\s+v[0-9]+,v[0-9]+,v[0-9]+,v0.t} 18  } }; { dg-final { scan-assembler-not {vfadd\.vf\s+v[0-9]+,v[0-9]+,fa[0-9],v0.t} } } Key build/test checks: { dg-final { scan-assembler-times {vfadd\.vv\s+v[0-9]+,v[0-9]+,v[0-9]+,v0.t} 18  } } | { dg-final { scan-assembler-not {vfadd\.vf\s+v[0-9]+,v[0-9]+,fa[0-9],v0.t} } } | { dg-final { scan-assembler-not {\tvf?merge\.v[vxi]m\t} } }
