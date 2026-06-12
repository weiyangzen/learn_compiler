# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/avg-floor-lsx.c

## Purpose
This file tests lowering of floor-average idioms to LSX `vavg` instructions on signed and unsigned byte/halfword elements.

## Important APIs/Data Structures
- Macro `TEST(TYPE, NAME)` emits one loop per covered type.
- Arrays `a_NAME`, `b_NAME`, and `c_NAME` are global test buffers.
- Scalar idiom is `(b[i] + c[i]) >> 1`.

## Control Flow
- Each generated function iterates over `N` elements and stores the averaged result.
- The optimizer should recognize the pattern and emit `vavg` instructions.

## Dependencies
- `-O3 -mlsx`.
- No additional headers.

## Integration Points
- Pairs with `avg-ceil-lsx.c` to cover both rounding directions for average idioms.
- Useful for multimedia/vector arithmetic regression coverage.

## Risks
- As with the ceil version, pattern recognition is source-shape dependent.
- The test checks presence only, not exact loop structure or runtime values.

## Test/Build Signals
- Positive assembler scans for `vavg.b`, `vavg.bu`, `vavg.h`, and `vavg.hu`.
- Compile-only.
