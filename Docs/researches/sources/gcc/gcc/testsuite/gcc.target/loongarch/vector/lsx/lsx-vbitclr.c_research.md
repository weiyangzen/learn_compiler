# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vbitclr.c

## Purpose
This file is a broad runtime test for LSX vector bit-clear operations with variable bit positions taken from a second vector. It verifies byte, halfword, word, and doubleword forms of `vbitclr`.

## Important APIs and Data Structures
- `__lsx_vbitclr_b`
- `__lsx_vbitclr_h`
- `__lsx_vbitclr_w`
- `__lsx_vbitclr_d`
- `__m128i` carries both source data and per-lane bit-index selectors.
- `ASSERTEQ_64` checks the produced vectors.

## Control Flow
`main` is a long straight-line battery of cases. Each case fills `op0` with the base value, `op1` with per-lane bit indexes, computes one `vbitclr_*` variant, and compares against a literal expected result. The file interleaves trivial zero cases with nontrivial masks, repeated all-ones inputs, mixed-width selector patterns, and examples where only some lanes are changed. This is one of the denser files in the subset because it covers all width variants extensively.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGNU options: `-mlsx -w -fno-strict-aliasing`

## Integration Points
The test exercises GCC's LSX intrinsic lowering for variable-position bit clearing. It is relevant to any backend logic that maps selector lane values to bit positions modulo lane width.

## Risks
- Because selectors are also raw bit patterns, understanding which bit should be cleared in each lane takes manual decoding.
- The test is runtime-only and does not ensure a specific mnemonic was emitted.
- Alias-based vector initialization is essential to the file's style and depends on the explicit compile flags.

## Test/Build Signals
- Requires a working LSX intrinsic environment.
- Runtime mismatches should reveal incorrect lane width handling or wrong selector interpretation.
- The large case count provides stronger confidence than the simpler logical-op files.
