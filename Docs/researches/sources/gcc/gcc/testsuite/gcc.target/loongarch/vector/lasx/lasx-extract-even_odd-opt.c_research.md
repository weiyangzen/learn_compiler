# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-extract-even_odd-opt.c

## Purpose
This test checks that GCC optimizes structured double-precision data movement into LASX interleave instructions when multiplying an adjoint matrix by a vector. The target pattern is extraction of even and odd elements via `xvilvl.d` and `xvilvh.d`.

## Important APIs/Data Structures
- `complex` stores four doubles: `ai`, `bi`, `ci`, `di`.
- `matrix` is a `6x6` array of `complex`.
- `vector` stores six `complex` values.
- Macros `CMUL` and `CSUM` expand the arithmetic for complex multiply-and-accumulate.

## Control Flow
`mult_adj_mat_vec()` is a doubly nested loop:
1. Outer loop zeroes accumulator `x` for each destination entry.
2. Inner loop computes `y = a->e[j][i] * b->c[j]`.
3. `CSUM` accumulates `y` into `x`.
4. The final accumulator is stored in `c->c[i]`.
The optimizer is expected to recognize paired double-lane movement opportunities inside this scalar-looking struct code.

## Dependencies
- GCC optimizer and vectorizer under `-O3`.
- LoongArch LASX lowering enabled by `-mlasx`.
- No helper headers; all data structures are local to the file.

## Integration Points
- Connects front-end struct field accesses to backend vector shuffle/interleave selection.
- Tests whether high-level complex arithmetic on aggregates can still expose LASX-friendly lane patterns.

## Risks
- The test is sensitive to optimizer heuristics because it relies on pattern recognition rather than explicit intrinsics.
- It checks for presence of interleave instructions, not for total instruction quality or runtime results.

## Test/Build Signals
- `dg-final` requires assembler matches for both `xvilvl.d` and `xvilvh.d`.
- `-O3 -mlasx` is the enabling configuration; if either optimization or LASX pattern recognition regresses, the scan fails.
