# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-xorsign-run.c

## Purpose
This file is the runtime companion for the vectorized xorsign optimization test. It checks that the helper loops defined in `lsx-xorsign.c` produce the same results as multiplying by `copysign(1, sign_source)` for both float and double arrays.

## Important APIs/Data Structures
The file includes `lsx-xorsign.c`, which provides `my_xorsign` and `my_xorsignf`. It defines fixed-size float and double arrays `a`, `b`, `r`, `ad`, `bd`, and `rd`, and uses `__builtin_copysign`/`__builtin_copysignf` in `check_xorsign` and `check_xorsignf` as the scalar reference model.

## Control Flow
`main` calls the vectorizable helpers, then invokes two `-O0` checking functions that compare every output element against the scalar reference expression. Any mismatch calls `abort`.

## Dependencies
The file depends on the included implementation file `lsx-xorsign.c`, on standard `abort`, and on a target with `loongarch_sx_hw` available at runtime. The `dg-options` enable `-O2 -ftree-vectorize -mlsx`.

## Integration Points
This is a runtime validation for a codegen test that expects GCC to vectorize copysign-based sign transfer into LSX logical operations. It ties semantic correctness to the compile-time optimization pattern exercised by the included source.

## Risks
Because the file includes another C source directly, any change in `lsx-xorsign.c` immediately changes the tested body here. The checks compare exact floating-point results, so unexpected differences in NaN or signed-zero handling would matter if those values were ever added to the test data.

## Test/Build Signals
The file uses `dg-do run` and `dg-require-effective-target loongarch_sx_hw`. A passing signal is successful vectorized compilation followed by both checker loops reaching the end without `abort`.
