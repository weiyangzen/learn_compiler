# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-muh.c

## Purpose
This code-generation test checks recognition of high-half multiply idioms for signed and unsigned 32-bit elements across both 128-bit and 256-bit vector lengths.

## Important APIs/Data Structures
- Global arrays `a[8]`, `b[8]`, `c[8]`.
- Functions `test1` and `test2` operate on 4 elements; `test3` and `test4` operate on 8 elements.
- The scalar idiom is `((long)x * (long)y) >> 32`, expected to map to `vmuh`/`xvmuh` signed and unsigned instructions.

## Control Flow
- Each function loops over its element count and assigns the high 32 bits of a widened multiplication result to `c[i]`.
- GCC should recognize the high-part multiply pattern and select width-appropriate vector instructions.

## Dependencies
- `-mlasx -O3`.
- Standard integer promotion rules; no helper headers besides implicit builtin environment.

## Integration Points
- Tests a classic vector idiom recovered from scalar code.
- Distinguishes LSX-width and LASX-width loops in the same file via element count.

## Risks
- The test only checks presence of target instructions, not whether all loops are vectorized optimally.
- It relies on the scalar source remaining simple enough for idiom recognition.

## Test/Build Signals
- Positive scans for `vmuh.w`, `vmuh.wu`, `xvmuh.w`, and `xvmuh.wu`.
- Compile-only with `-O3`.
