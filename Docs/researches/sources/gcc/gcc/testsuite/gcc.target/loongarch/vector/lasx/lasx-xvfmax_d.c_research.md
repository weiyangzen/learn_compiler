# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvfmax_d.c

## Purpose
This file validates LASX double-precision lane-wise maximum and minimum selection via `__lasx_xvfmax_d` and `__lasx_xvfmin_d`. It focuses on exact lane choice rather than approximate numeric equivalence.

## Important APIs/data structures
- `__lasx_xvfmax_d(__m256d, __m256d)`: lane-wise floating maximum.
- `__lasx_xvfmin_d(__m256d, __m256d)`: lane-wise floating minimum.
- `__m256d`: packed double container for operands and results.
- `ASSERTEQ_64`: exact 64-bit lane comparator.

## Control flow
The file starts with a series of `xvfmax_d` cases, comparing equal values, zeros against nonzeros, and mixed bit-pattern operands. The second half moves to `xvfmin_d` and mirrors the same style with expected minima. Each case is explicit and standalone: initialize `op0` and `op1`, initialize the expected result vector, call the intrinsic, assert the outcome, then continue. There are several repeated all-zero cases serving as simple controls.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- `-mlasx -w -fno-strict-aliasing`

## Integration points
This file is part of the backend’s floating comparison/select validation, where correctness depends on both numeric ordering and special-value handling. It complements the absolute-value variants in `lasx-xvfmaxa_d.c` and the float-width variant in `lasx-xvfmax_s.c`.

## Risks
- Because operands are encoded as raw bits, some cases are hard to interpret without decoding whether they represent ordinary doubles, signed zeros, infinities, or NaNs.
- `max`/`min` semantics around special values are often target-specific or convention-sensitive, so exact bit expectations can fail across semantic tweaks.
- The repeated zero cases improve sanity checking but leave less room for broader coverage categories in a relatively small file.

## Test/build signals
- Build signal: requires LASX support and intrinsic header availability.
- Runtime signal: verifies both maximum and minimum selection using exact 64-bit results.
- Comparative signal: the mixture of equal inputs, zero inputs, and dissimilar bit patterns is aimed at catching lane-selection and operand-order regressions.
