# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfcmp_caf.c

## Purpose
This runtime test validates the LSX floating compare `caf` form for both single- and double-precision lanes. The expected outputs show whether each lane produces an all-zero or all-one compare mask under the architecture's `caf` predicate semantics.

## Important APIs/Data Structures
- `__lsx_vfcmp_caf_s` and `__lsx_vfcmp_caf_d` are the intrinsics under test.
- `__m128` and `__m128d` provide float and double inputs; results are captured as `__m128i` mask vectors.
- `ASSERTEQ_64` is used because compare results are represented as packed integer masks.
- Raw integer payload writes allow the cases to include zeros, infinities, NaNs, and arbitrary bit patterns.

## Control Flow
- `main` begins with a block of single-precision compare cases, then continues with double-precision cases.
- Each case seeds both operands, performs one compare, and verifies the resulting mask vector.
- Most expectations in the visible cases are zero masks, making this file primarily a negative-space semantic check for where `caf` should not report matches.

## Dependencies
- Depends on `lsxintrin.h` and the shared correctness header.
- Built with `-mlsx -w -fno-strict-aliasing`.

## Integration Points
- Tests compare-mask semantics for a specific LSX floating predicate, complementing the broader vectorizer-oriented compare tests in `lsx-vcond-2.c`.
- Helps ensure direct intrinsic calls and backend predicate mapping agree.

## Risks
- Predicate names like `caf` are opaque without LSX compare documentation, so the test intent is harder to infer from the file alone.
- Because many cases expect zero, accidental undercoverage of positive-mask behavior is a risk.

## Test/Build Signals
- Requires LSX support to compile and run.
- Runtime success is determined by `ASSERTEQ_64`.
- No `scan-assembler` directives are present; this is a semantic mask-validation test.
