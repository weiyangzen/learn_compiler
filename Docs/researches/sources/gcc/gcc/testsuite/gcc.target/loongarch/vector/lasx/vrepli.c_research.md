# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vrepli.c

## Purpose
This test checks constant vector splat formation under LASX-enabled compilation. It expects GCC to materialize repeated lane constants using immediate vector-load instructions.

## Important APIs/Data Structures
- Global 128-bit vector `f` and 256-bit vector `g`.
- `test` defines `constexpr int x = (int) 0xdddddddd;` and splats it into both vectors with compound literals.
- Assembly checks expect `vldi` for LSX-width and `xvldi` for LASX-width splats.

## Control Flow
- `test` is straight-line: define one constant and assign two vector literals.
- GCC should fold the repeated constant into immediate vector load instructions.

## Dependencies
- `-O2 -mlasx`.
- GNU vector extensions and C++-style `constexpr` accepted by the testsuite compiler mode in use.

## Integration Points
- Tests constant materialization quality for both 128-bit and 256-bit vector widths in one source.
- Relevant to frontend constant folding and backend immediate encoding support.

## Risks
- The use of `constexpr` is unusual in a `.c` file and depends on GCC extension handling in the testsuite configuration.
- Immediate materialization strategies can vary across backend revisions.

## Test/Build Signals
- `scan-assembler "\tvldi\t\\$vr[0-9]+,221"`.
- `scan-assembler "\txvldi\t\\$xr[0-9]+,221"`.
- Compile-only.
