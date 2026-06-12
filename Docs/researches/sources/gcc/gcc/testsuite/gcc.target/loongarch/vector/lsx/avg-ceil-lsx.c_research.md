# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/avg-ceil-lsx.c

## Purpose
This test checks that average-with-round-up idioms on small integer types are recognized and lowered to LSX `vavgr` instructions.

## Important APIs/Data Structures
- Macro `TEST(TYPE, NAME)` defines three arrays and one function per type.
- Covered types are signed/unsigned `char` and `short`.
- Source idiom is `(b[i] + c[i] + 1) >> 1`.

## Control Flow
- Each generated function loops over `N` elements and stores the rounded-up average into `a_NAME[i]`.
- GCC should map the idiom to the corresponding `vavgr` variant by element type and signedness.

## Dependencies
- `-O3 -mlsx`.
- No helper headers.

## Integration Points
- LSX auto-vectorization idiom test for rounded averaging, a common media kernel operation.
- Companion to the floor-average variant.

## Risks
- Exact instruction selection depends on preserving the arithmetic idiom through optimization.
- Presence checks do not guarantee all generated functions vectorized as intended.

## Test/Build Signals
- Positive assembler scans for `vavgr.b`, `vavgr.bu`, `vavgr.h`, and `vavgr.hu`.
- Compile-only.
