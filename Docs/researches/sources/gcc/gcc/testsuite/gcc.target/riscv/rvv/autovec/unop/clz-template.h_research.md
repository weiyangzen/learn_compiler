# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/clz-template.h

## Purpose
This header defines the shared unary count-leading-zero kernels for integer RVV tests.

## Important APIs/Data Structures
The key macros are `TEST_TYPE` and `TEST_ALL`, which generate `vclz_<TYPE>` functions across the integer type matrix. Each function writes the result of `__builtin_clz(a[i])` into `dst[i]` for every lane.

## Control Flow
Every generated function is a single counted loop over `n`. The loop body is intentionally minimal so that the vectorizer’s handling of the builtin is the main thing under test.

## Dependencies
It depends only on `stdint-gcc.h`. Local consumers in this subset are the compile-only opcode checks and the runtime harnesses.

## Integration Points
The header is included directly by the `clz-1.c` compile check and by the corresponding runtime harness. It is the shared definition point for this unary builtin family.

## Risks
The C builtins `__builtin_clz` are undefined for zero inputs, so any runtime harness that feeds zero must be read carefully. Narrow integer arguments are also promoted before the builtin call, which is part of the test surface.

## Test/Build Signals
This header has no local DejaGNU directives. Downstream files validate it through assembly scans for `vclz.v` or `vctz.v` and through runtime assertions.
