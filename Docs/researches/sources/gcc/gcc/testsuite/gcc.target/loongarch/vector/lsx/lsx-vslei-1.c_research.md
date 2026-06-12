# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vslei-1.c

## Purpose
This file tests signed LSX less-than-or-equal comparisons against immediates. It checks `__lsx_vslei_b`, `__lsx_vslei_h`, `__lsx_vslei_w`, and `__lsx_vslei_d` to ensure immediate-form signed comparisons produce the correct mask vectors.

## Important APIs/data structures
- `__m128i`: active vector type for input and output.
- `__lsx_vslei_b`, `__lsx_vslei_h`, `__lsx_vslei_w`, `__lsx_vslei_d`: signed immediate compare intrinsics.
- Signed immediate literals are embedded directly in each call and are the central test inputs.
- `ASSERTEQ_64(__LINE__, expected, actual)` performs verification.

## Control flow
`main` is a straight sequence of 34 cases. Each case:
1. Initializes a vector operand and the expected mask.
2. Invokes a signed immediate compare.
3. Checks the result.

The file exists to separate immediate-encoding semantics from vector-vector compare behavior. It emphasizes literal thresholds and sign handling rather than relations between two runtime vectors.

## Dependencies
- `../simd_correctness_check.h`.
- `<lsxintrin.h>`.
- DejaGnu compile flags `-mlsx -w -fno-strict-aliasing`.

## Integration points
- Complements `lsx-vsle-1.c` by validating the immediate operand encoding path for the same signed comparison family.
- Exercises intrinsic lowering where the compiler must encode small signed constants into instruction form rather than load a second vector.
- Runs inside the ordinary LSX runtime testsuite flow.

## Risks
- The semantic risk is mostly in immediate sign extension and lane-width interpretation; sampled literals may still miss some backend encoding edge cases.
- Manual expected masks can be hard to audit when many cases differ only by immediate threshold.
- Template noise from unused locals remains.

## Test/build signals
- Runtime test compiled with `-mlsx -w -fno-strict-aliasing`.
- Contains 34 `ASSERTEQ_64` checks.
- Covers signed immediate `vslei_*` forms for four lane widths.
- A pass indicates correct immediate compare lowering and lane-mask generation for the sampled constants.
