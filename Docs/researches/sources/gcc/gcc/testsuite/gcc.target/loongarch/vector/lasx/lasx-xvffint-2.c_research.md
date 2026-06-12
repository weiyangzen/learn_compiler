# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvffint-2.c

## Purpose
This file is the unsigned companion to `lasx-xvffint-1.c`. It validates LASX conversions from unsigned integer lanes into floating-point lanes using `__lasx_xvffint_d_lu` and `__lasx_xvffint_s_wu`.

## Important APIs/data structures
- `__lasx_xvffint_d_lu(__m256i)`: converts unsigned 64-bit integer lanes to double-precision lanes.
- `__lasx_xvffint_s_wu(__m256i)`: converts unsigned 32-bit integer lanes to single-precision lanes.
- `__m256i`, `__m256`, `__m256d`: vector storage for integer inputs and float/double outputs.
- `ASSERTEQ_64` and `ASSERTEQ_32`: exact raw-lane validators.

## Control flow
`main` first runs a block of `xvffint_d_lu` cases. These include zero, small positive magnitudes, alternating patterned values, large random-looking 64-bit payloads, `0xffffffffffffffff`, and exact power-of-two-style values like `0x0000000100000000`. The second block switches to `xvffint_s_wu`, again testing zeros, max-width unsigned payloads, and small scalar values embedded in vector lanes. Each case is independent and follows the same setup-call-assert rhythm.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- DejaGnu options `-mlasx -w -fno-strict-aliasing`

## Integration points
The file exercises GCC’s lowering of unsigned numeric conversions, which is a separate semantic path from the signed conversions in the adjacent test file. Because expected outputs are encoded directly as IEEE-754 bit patterns, this reportable test outcome depends on correct intrinsic expansion, correct unsigned interpretation of source lanes, and consistent vector lane ordering across the LASX implementation.

## Risks
- Unsigned max values and large high-bit-set inputs are the critical edge cases here; they can fail if the backend accidentally routes through signed conversion semantics.
- The test exposes precision-boundary behavior for large 64-bit integers converted to double. Any backend change around rounding or canonicalization will surface immediately.
- As with the other files, the aliasing-heavy setup requires the explicit `-fno-strict-aliasing` build flag.

## Test/build signals
- Build signal: requires LASX intrinsic availability and a LoongArch target that accepts `-mlasx`.
- Runtime signal: two separate conversion families are checked, one for unsigned 64-bit inputs and one for unsigned 32-bit inputs.
- Edge-case signal: the presence of all-ones inputs, exact large powers, and mixed random patterns indicates this file is intended to catch signedness regressions, not just nominal conversions.
