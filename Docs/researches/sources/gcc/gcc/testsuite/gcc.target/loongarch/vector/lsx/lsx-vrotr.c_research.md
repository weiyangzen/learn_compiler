# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vrotr.c

## Purpose
This file validates variable-count rotate-right intrinsics for LSX. It checks byte, halfword, word, and doubleword per-lane rotations where the rotate amount is supplied by another vector.

## Important APIs/data structures
- `__m128i` is used for source data, rotate-count vectors, expected results, and actual results.
- Tested intrinsics are `__lsx_vrotr_b`, `h`, `w`, and `d`.
- `ASSERTEQ_64` provides vector comparison.
- There is one incidental `__lsx_vpickve2gr_hu` scalar extraction call without an assertion.

## Control flow
`main` is a series of independent rotation checks. Each block initializes a data vector and a count vector, calls one `vrotr` intrinsic, and compares against a hand-computed result. Cases cover zero counts, all-ones counts, irregular counts, asymmetric lane payloads, and patterns chosen to show wraparound rather than plain shifts.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- LSX compile options in the DejaGNU header

## Integration points
This is part of the LoongArch LSX runtime regression suite and complements `lsx-vrotri.c`, which covers immediate rotate counts. Together they exercise both data-dependent and constant-count rotate lowering.

## Risks
- The unasserted scalar extraction call adds noise but no direct correctness signal.
- Variable rotate semantics often depend on masked count widths; the test encodes that behavior implicitly rather than documenting it.
- No scan-assembler checks mean a synthesized shift/or sequence could still pass if it computes the same result.

## Test/build signals
- Positive signal: all four rotate widths are covered with data-dependent counts.
- Positive signal: operand patterns clearly distinguish rotate from logical shift behavior.
- Gap: no explicit performance or instruction-form validation.
