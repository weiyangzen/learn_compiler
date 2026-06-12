# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vilvh.c

## Purpose
This testcase validates the LSX `vilvh` interleave-high family. It checks that the high halves of two vectors are interleaved correctly at byte, halfword, word, and doubleword granularity.

## Important APIs/data structures
- `__lsx_vilvh_b`, `__lsx_vilvh_h`, `__lsx_vilvh_w`, `__lsx_vilvh_d`: interleave-high intrinsics for different lane widths.
- `__m128i`: vector container used for source and expected packed values.
- `ASSERTEQ_64(__LINE__, expected, actual)`: runtime result checker.

## Control flow
The file implements a single straight-line `main`. Each block creates two input vectors, an expected interleaved result, calls one `vilvh` intrinsic, and asserts equality. The cases cover trivial zero inputs, all-ones inputs, asymmetric source vectors, and mixed bit patterns that expose lane ordering and the distinction between taking high halves versus low halves.

## Dependencies
- `../simd_correctness_check.h` for assertions.
- `<lsxintrin.h>` for intrinsic declarations and vector types.
- DejaGNU options `-mlsx -w -fno-strict-aliasing`.

## Integration points
This file sits in the LSX permutation/shuffle portion of the testsuite. It complements `lsx-vilvl.c`, which exercises the low-half interleave variants. Together they verify that GCC’s LoongArch backend maps the builtin API to the correct lane-shuffle instructions.

## Risks
- Interleave behavior is highly lane-order-sensitive, and the file does not explain the lane numbering model inline.
- Since the expected vectors are encoded as 64-bit chunks, mistakes in endianness assumptions would be easy to make during maintenance.
- The test only checks chosen examples, so a backend bug affecting particular immediates or register-allocation contexts may not be seen here.

## Test/build signals
- Runtime pass/fail is driven by `ASSERTEQ_64`.
- Build success indicates the `vilvh` builtin family is available with `-mlsx`.
- The mixed-width coverage provides a targeted backend regression signal for shuffle lowering and high-half lane selection.
