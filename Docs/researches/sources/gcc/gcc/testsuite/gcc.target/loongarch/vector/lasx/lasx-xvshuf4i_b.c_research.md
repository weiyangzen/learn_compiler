# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvshuf4i_b.c

## Purpose
This file tests the LASX `xvshuf4i` shuffle family, which rearranges fixed groups of lanes according to an immediate selector. Despite the filename ending in `_b`, the file covers `__lasx_xvshuf4i_b`, `__lasx_xvshuf4i_h`, `__lasx_xvshuf4i_w`, and the two-source form `__lasx_xvshuf4i_d`.

## Important APIs/Data Structures
- `__m256i`: vector storage used throughout the file.
- `__lasx_xvshuf4i_b/h/w(vec, imm)`: single-source immediate shuffle intrinsics for byte, halfword, and word groupings.
- `__lasx_xvshuf4i_d(vec0, vec1, imm)`: doubleword shuffle variant that draws from two input vectors.
- `ASSERTEQ_64(__LINE__, expected, actual)`: shared vector equality macro.

The chosen test patterns often repeat recognizable sub-lane values so the shuffle result can be inspected visually from the hex literals.

## Control Flow
The file is organized as a straight-line case table:
- Several byte shuffle cases.
- Several halfword shuffle cases.
- Several word shuffle cases.
- Several two-source doubleword shuffle cases.

Each case loads the source vectors, applies one immediate shuffle, and checks the exact expected arrangement. The `d` form is the main structural exception because it uses both `__m256i_op0` and `__m256i_op1`, while the narrower forms are single-input shuffles.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu options `-mlasx -w -fno-strict-aliasing`

The file depends on the compiler mapping each immediate selector to the correct lane permutation pattern.

## Integration Points
- GCC builtin support for `xvshuf4i` intrinsics.
- LoongArch LASX backend lowering of immediate shuffle operations.
- Shared SIMD correctness infrastructure for vector result comparison.

Because the file spans multiple element widths and both one-source and two-source forms, it is a compact integration test for a wider shuffle family rather than a single builtin.

## Risks
- Shuffle tests are brittle to misunderstanding of selector encoding; a wrong oracle can look like a backend failure.
- The filename understates the actual scope, which can mislead maintainers scanning by path alone.
- The test cases are good for spot checks but do not fully enumerate all immediate patterns or cross-width interactions.

## Test/Build Signals
- Success: every `xvshuf4i` permutation matches the hard-coded expected vector and `main` returns `0`.
- Failure: the harness reports the exact failing line, which is useful because every case uses a different immediate selector.
- Build signal: compile failures indicate missing LASX shuffle intrinsic support or signature mismatches, especially for the two-source `__lasx_xvshuf4i_d` form.
