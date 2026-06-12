# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vadd.c

## Purpose
This file is a runtime semantic test for LSX vector addition instructions, covering multiple lane widths and the quadword-style `__lsx_vadd_q` form in addition to the standard byte, halfword, word, and doubleword adds.

## Important APIs/data structures
The file uses `__m128i` values loaded via 64-bit alias writes and checked with `ASSERTEQ_64`. The important intrinsics are `__lsx_vadd_b`, `__lsx_vadd_h`, `__lsx_vadd_w`, `__lsx_vadd_d`, and `__lsx_vadd_q`.

## Control flow
`main` runs a long list of hand-authored test cases. Each case initializes two operands and an expected result, invokes one `vadd` intrinsic, and validates lane-wise output. The sequence starts with simple zero cases, then expands into mixed values, negative patterns, and wraparound-oriented inputs across the supported widths.

## Dependencies
It depends on `lsxintrin.h`, the external correctness harness, and LSX runtime execution. The file also relies on `-fno-strict-aliasing` because the vector payloads are populated through `unsigned long *` views.

## Integration points
This is an end-to-end intrinsic execution test, not just a codegen scan. It complements `lsx-builtin.c` by checking that emitted add instructions produce correct results for representative operand patterns. The presence of `__lsx_vadd_q` also gives coverage to a less common add form that simple smoke tests might not stress semantically.

## Risks
The encoded vectors are dense and the expected results are manual, so maintenance mistakes are possible. The case set is representative but not exhaustive, and the file does not isolate failures by subtest beyond the line-number-based assertion reports.

## Test/build signals
The file is built with `-mlsx -w -fno-strict-aliasing` and passes when every `ASSERTEQ_64` check succeeds. Any mismatch signals a regression in one of the LSX addition variants.
