# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/vect-insert-128-256-result.c

## Purpose
This runtime test validates insertion of a 128-bit vector into either the low or high half of a 256-bit LASX vector across float, double, and integer types.

## Important APIs/Data Structures
- Uses `__lasx_insert_128_lo_s/hi_s`, `__lasx_insert_128_lo_d/hi_d`, and `__lasx_insert_128_lo/hi`.
- Mixes `__m128*` insertion payloads with `__m256*` destination vectors.
- Assertion helpers compare the resulting 256-bit vectors against exact expectations.

## Control Flow
- `main` constructs one 256-bit base vector and one or two 128-bit replacement halves per type family.
- It computes expected low-insert and high-insert vectors, calls the helper, and checks results.
- Successful completion implies correct half selection and lane ordering.

## Dependencies
- `<lasxintrin.h>`.
- `../simd_correctness_check.h`.
- LASX execution test options with aliasing relaxed.

## Integration Points
- Semantic companion to the assembly-oriented `vect-insert-128-256.c`.
- Important for verifying helper behavior used by codegen for subvector insertion patterns.

## Risks
- Manual expected vectors are error-prone.
- Coverage is representative, not exhaustive across all possible payload values.

## Test/Build Signals
- Runtime assertion-based test.
- No local assembler scans.
