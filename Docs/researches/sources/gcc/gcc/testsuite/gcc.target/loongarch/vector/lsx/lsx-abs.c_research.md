# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-abs.c

## Purpose
This test verifies that loops calling scalar `abs` and `labs` are vectorized to LSX sign-conversion instructions rather than staying scalar.

## Important APIs/Data Structures
- Global arrays `a[4]`, `b[4]`, `la[2]`, and `lb[2]`.
- External declarations `abs(int)` and `labs(long)`.
- Functions `foo1` and `foo2` apply those library functions elementwise.

## Control Flow
- `foo1` loops over four `int` elements and assigns `a[i] = abs(b[i])`.
- `foo2` loops over two `long` elements and assigns `la[i] = labs(lb[i])`.
- Compiler vectorization should turn these into LSX absolute-value style operations reflected by `vsigncov`.

## Dependencies
- `-O2 -mlsx`.
- Standard library function declarations supplied locally as externs.

## Integration Points
- Tests builtin/library-call recognition feeding vectorization.
- Covers both 32-bit and 64-bit signed integer absolute value.

## Risks
- The scan is for `vsigncov.*`, which reflects a particular LSX lowering choice rather than abstract absolute-value semantics.
- Because only instruction counts are checked, fallback scalar code mixed with one vector op could still pass if patterns are loose.

## Test/Build Signals
- `scan-assembler-times "vsigncov.w" 1`.
- `scan-assembler-times "vsigncov.d" 1`.
- Compile-only.
