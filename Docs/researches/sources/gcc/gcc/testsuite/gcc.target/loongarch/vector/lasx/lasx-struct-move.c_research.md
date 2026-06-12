# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-struct-move.c

## Purpose
This test checks address-generation quality for copying a struct that is large enough to invite LASX-friendly movement patterns. It focuses on indexed struct assignment rather than explicit intrinsics.

## Important APIs/Data Structures
- `struct vec` contains `int vec_a[32]`, `double vec_b[5]`, and `char vec_c[32]`.
- `foo(struct vec *dest, struct vec *src, int index)` performs `dest[index] = *src`.
- The assembler scan expects three uses of `alsl.d`.

## Control Flow
The source code has one aggregate assignment. The compiler must:
1. Compute `dest + index`.
2. Materialize the struct copy.
3. Generate efficient address arithmetic for the destination slot.

## Dependencies
- `-O2 -lasx` as written in the test directive.
- GCC aggregate copy expansion and LoongArch address-generation logic.

## Integration Points
- Connects high-level struct assignment to low-level addressing and block move generation.
- Although LASX is enabled, the explicit scan is about address arithmetic rather than a named LASX opcode.

## Risks
- This test is narrow: it only checks for `alsl.d` count, not whether the data move itself is optimal.
- Because the directive uses `-lasx` textually, any driver-option handling change around that spelling could affect the test environment.

## Test/Build Signals
- Compile-only test with `scan-assembler-times "alsl\\.d" 3`.
- Failure usually points to address computation changes in the backend.
