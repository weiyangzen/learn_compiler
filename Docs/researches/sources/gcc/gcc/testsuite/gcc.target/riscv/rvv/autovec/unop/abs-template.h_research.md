# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/abs-template.h

## Purpose
This header defines the shared absolute-value kernels for integer and floating-point unary-operation tests. It is the source template behind both compile-time opcode checks and runtime semantic checks.

## Important APIs/Data Structures
Its APIs are the macros `TEST_TYPE`, `TEST_TYPE2`, `TEST_TYPE3`, and `TEST_ALL`. They generate `vabs_<TYPE>` functions that call `__builtin_abs`, `__builtin_llabs`, or `__builtin_fabs` depending on scalar width and domain.

## Control Flow
Every generated function is a single `for (int i = 0; i < n; i++)` loop assigning the absolute value of `a[i]` into `dst[i]`. There is no masking or multi-array dependency.

## Dependencies
It depends only on `stdint-gcc.h`. Local consumers in this subset are the compile wrappers for RV32/RV64 and the two runtime harnesses.

## Integration Points
The header is the shared definition point for `abs-run.c`, `abs-zvfh-run.c`, `abs-rv32gcv.c`, and `abs-rv64gcv.c`. Those files layer target features and oracle logic on top of this common loop family.

## Risks
The macros intentionally route different types to different builtins, so edits must preserve that mapping. `_Float16` support also depends on target feature availability rather than anything enforced in the header itself.

## Test/Build Signals
This header has no direct DejaGNU directives. Downstream files validate it through runtime assertions and assembly scans for `vrsub`, `vmax`, and `vfabs` patterns.
