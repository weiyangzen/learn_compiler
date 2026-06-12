# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/wide-mul-reduc-2.c

## Purpose
This test verifies dot-product style recognition for a sum reduction of widened 32-bit multiplies. It expects both middle-end `DOT_PROD_EXPR` formation and LASX multiply-add widening instructions.

## Important APIs/Data Structures
- Typedefs `i32` and `i64`.
- Global arrays `x[8]` and `y[8]`.
- Function `test` reduces `ret += (i64) x[i] * y[i];`.

## Control Flow
- `test` accumulates eight widened products into a 64-bit scalar.
- GCC should convert the loop into dot-product form and later emit `xvmaddw(ev|od).d.w`.

## Dependencies
- `-O2 -mlasx -fdump-tree-optimized`.
- No additional headers.

## Integration Points
- Connects middle-end dot-product recognition to backend LASX instruction selection.
- Strong regression target for reduction vectorization quality.

## Risks
- The tree-dump and assembler checks together are powerful but also fragile to optimizer refactoring.
- It tests one exact reduction form and may not generalize to more complex surrounding code.

## Test/Build Signals
- `scan-tree-dump "DOT_PROD_EXPR" "optimized"`.
- `scan-assembler "xvmaddw(ev|od)\\.d\\.w"`.
- Compile-only.
