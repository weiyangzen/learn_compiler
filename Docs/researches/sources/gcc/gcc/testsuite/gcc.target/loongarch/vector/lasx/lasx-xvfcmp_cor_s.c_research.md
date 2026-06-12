# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfcmp_cor_s.c

## Purpose
This file validates the LASX `cor` floating-point compare condition for both single- and double-precision vectors. Although named `_s`, it covers `__lasx_xvfcmp_cor_s` and `__lasx_xvfcmp_cor_d`, and also includes a small amount of scalar lane extraction via `__lasx_xvpickve2gr_wu` to sanity-check specific packed results.

## Important APIs/Data Structures
- `__m256` and `__m256d` are used for single- and double-precision compare operands.
- `__m256i` stores compare mask outputs.
- `__lasx_xvfcmp_cor_s` and `__lasx_xvfcmp_cor_d` are the primary tested intrinsics.
- `__lasx_xvpickve2gr_wu` extracts a 32-bit lane to a scalar register in two observed cases, adding a secondary validation path beyond whole-vector comparison.
- `ASSERTEQ_64` checks the packed result masks, while scalar temporaries capture extracted lane values.

## Control Flow
- `main()` begins with six single-precision `cor_s` scenarios.
- The remainder of the file transitions to double-precision `cor_d` scenarios.
- Most cases follow the standard pattern of operand setup, expected-mask setup, intrinsic call, and `ASSERTEQ_64`.
- Two later cases additionally extract a lane from a vector with `__lasx_xvpickve2gr_wu`, indicating spot verification of lane placement or scalar access behavior.
- The file remains branch-free and ends with `return 0`.

## Dependencies
- `../simd_correctness_check.h` for vector assertions.
- `<lasxintrin.h>` for compare intrinsics, vector types, and lane extraction intrinsic.
- LASX-enabled compile target with strict-aliasing disabled.

## Integration Points
- Participates in GCC’s LoongArch LASX compare-condition regression suite.
- Bridges vector compare semantics with scalar lane extraction, which slightly broadens its integration surface compared with sibling compare files.
- The combined single/double coverage helps validate consistent handling of the `cor` condition code across precisions.

## Risks
- The filename understates the mixed single/double scope.
- Presence of `__lasx_xvpickve2gr_wu` means the file is not a pure compare test; a failure could stem from lane extraction rather than compare generation.
- As in sibling files, raw bit patterns are exact but hard to interpret without LASX floating compare semantics.
- The repeated zero and all-ones fixtures suggest some redundancy, which can inflate size without necessarily expanding semantic coverage proportionally.

## Test/Build Signals
- Build signal: compile with `-mlasx -w -fno-strict-aliasing`.
- Runtime signal: 21 assertion sites were observed, with intrinsic counts of 6 `cor_s`, 12 `cor_d`, and 2 lane extractions via `__lasx_xvpickve2gr_wu`.
- Behavioral signal: many expected masks are all ones in early ordered-looking cases, while later mixed masks indicate per-lane differentiation.
- Completion signal: success is all checks passing and `main` returning `0`.
