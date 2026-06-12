# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/wide-mul-reduc-1.c

## Purpose
This test checks optimized-tree recognition of widening multiplication in an XOR reduction. It wants GCC to represent the loop using explicit `WIDEN_MULT_EVEN_EXPR` and `WIDEN_MULT_ODD_EXPR` nodes.

## Important APIs/Data Structures
- Typedefs `i32` and `i64`.
- Global arrays `x[8]` and `y[8]`.
- Function `test` reduces `ret ^= (i64) x[i] * y[i];`.

## Control Flow
- `test` initializes `ret = 0`, loops over eight elements, widens each product to 64 bits, XORs it into the accumulator, and returns the result.
- The important observation point is the optimized tree dump, not final assembly.

## Dependencies
- `-O2 -mlasx -fdump-tree-optimized`.
- No helper headers.

## Integration Points
- Middle-end representation test for wide multiplies feeding a non-additive reduction.
- Companion to `wide-mul-reduc-2.c`, which targets dot-product recognition.

## Risks
- Dump-node names are implementation details and can change with optimizer refactors.
- The test proves recognition in GIMPLE but not the final machine instruction sequence.

## Test/Build Signals
- `scan-tree-dump "WIDEN_MULT_EVEN_EXPR" "optimized"`.
- `scan-tree-dump "WIDEN_MULT_ODD_EXPR" "optimized"`.
- Compile-only.
