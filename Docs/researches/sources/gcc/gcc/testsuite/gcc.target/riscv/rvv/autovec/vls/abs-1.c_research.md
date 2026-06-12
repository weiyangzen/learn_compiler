# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/abs-1.c

## Purpose
This compile-only RVV autovec test verifies vectorized floating absolute-value lowering for `_Float16`, `float`, and `double` across a wide range of fixed VLS lengths.

## Important APIs/Data Structures
- The file includes `def.h` and uses `DEF_OP_V` to instantiate many functions without spelling out each loop body locally.
- The generated families cover `_Float16` lengths 2 through 2048, `float` lengths 2 through 1024, and `double` lengths 2 through 512.
- The builtin under test is `__builtin_fabs`.

## Control Flow
Macro expansion creates one function per element type and vector length. GCC should recognize the elementwise absolute-value pattern, vectorize it, and emit `vfabs.v` without extra CSR reads.

## Dependencies
- Includes "def.h".
- Requires RVV plus `zvfh` and a large `zvl4096b` configuration.
- Uses `-ffast-math` and `-fdump-tree-optimized` so the test can inspect both generated assembly and optimized GIMPLE.

## Integration Points
This file sits in the VLS autovec regression suite and acts as a canonical check that GCC recognizes vector floating absolute value directly rather than scalarizing or mis-vectorizing it.

## Risks
- The local file does not expose the loop bodies because they come from `def.h`, so debugging failures requires following macro expansion externally.
- Assembler-count assertions depend on exactly how many instantiations remain vectorized.
- Fast-math assumptions may hide corner-case IEEE behavior regressions that this test is not trying to cover.

## Test/Build Signals
- `/* { dg-do compile } */`
- `/* { dg-options "-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -mrvv-max-lmul=m8 -ffast-math -fdump-tree-optimized" } */`
- `/* { dg-final { scan-assembler-times {vfabs\.v\s+v[0-9]+,\s*v[0-9]+} 30 } } */`
- `/* { dg-final { scan-assembler-not {csrr} } } */`
- `/* { dg-final { scan-tree-dump-not "1,1" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "2,2" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "4,4" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "16,16" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "32,32" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "64,64" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "128,128" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "256,256" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "512,512" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "1024,1024" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "2048,2048" "optimized" } } */`
- `/* { dg-final { scan-tree-dump-not "4096,4096" "optimized" } } */`
