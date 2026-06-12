# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-ld-st-imm12.c

## Purpose
This test ensures LASX vectorized loads and stores can use direct 12-bit immediates for the chosen memory accesses, avoiding extra address materialization with `addi.d`.

## Important APIs/Data Structures
- External arrays `short a[1000], b[1000], c[1000]`.
- Function `test` casts `short *` pointers offset by one element to `int *` and processes indices `501` through `516`.
- Negative assembly check forbids `addi.d`.

## Control Flow
- `test` loops over a narrow constant index range and performs `c = a + b` on `int`-sized elements.
- The fixed offset arithmetic is chosen so an efficient vector load/store addressing mode should suffice.

## Dependencies
- `-march=loongarch64 -mabi=lp64d -mlasx -O2`.
- No extra headers.

## Integration Points
- Tests address-mode selection in the vectorizer/backend rather than arithmetic semantics.
- Useful for ensuring offset folding remains effective under LASX vectorized memory ops.

## Risks
- The pointer casts create an intentionally odd alignment/offset situation, so optimizer behavior may be sensitive to alias or alignment reasoning.
- The negative check only covers `addi.d`; alternative extra address-setup instructions are not explicitly forbidden.

## Test/Build Signals
- `scan-assembler-not "addi.d"`.
- Compile-only.
