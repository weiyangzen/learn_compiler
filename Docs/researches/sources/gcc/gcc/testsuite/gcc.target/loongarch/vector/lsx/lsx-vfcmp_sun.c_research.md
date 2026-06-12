# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vfcmp_sun.c

## Purpose
This source tests the signaling unordered compare predicate for LSX. Its role is to verify that unordered cases produce true masks and ordinary ordered cases produce false masks under the signaling unordered condition.

## Important APIs/data structures
- `__lsx_vfcmp_sun_s` and `__lsx_vfcmp_sun_d` are the target intrinsics.
- `__m128`, `__m128d`, and `__m128i` are used for operand construction and mask comparison.
- `ASSERTEQ_64` validates each produced result vector.

## Control flow
The program is a single basic block of repeated test cases. For every case it sets the input lanes as raw integers, writes the expected mask, executes the signaling unordered compare, and asserts. Most of the visible coverage is on single-precision lanes, with double-precision checks included later in the file.

## Dependencies
- `../simd_correctness_check.h`
- `<lsxintrin.h>`
- DejaGnu options `-mlsx -w -fno-strict-aliasing`

## Integration points
This file is part of the LoongArch LSX compare-predicate matrix in GCC's testsuite. It specifically verifies signaling unordered semantics, which are easy to regress when compare opcode tables or intrinsic mappings are adjusted.

## Risks
- The file is terse and assumes the reader understands which hex encodings should trigger unordered behavior.
- The repeated raw-store pattern depends on suppressed aliasing warnings and could be brittle if the harness conventions change.
- Directed coverage means some NaN payload combinations may remain untested.

## Test/build signals
- Successful runtime checks show that signaling unordered comparisons return the correct lane masks.
- A failure would usually indicate incorrect exceptional-value handling or the wrong predicate mapping in the backend.
- The explicit expected masks also verify mask lane placement, not just boolean truth.
