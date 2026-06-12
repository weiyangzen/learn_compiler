# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vbitseti.c

## Purpose
This file checks the immediate-index LSX `vbitseti` intrinsics. Instead of reading bit positions from a second vector, each intrinsic receives a compile-time immediate, so the test focuses on immediate decoding and lane-local bit setting for byte, halfword, word, and doubleword element sizes.

## Important APIs/Data Structures
- `__lsx_vbitseti_b`, `__lsx_vbitseti_h`, `__lsx_vbitseti_w`, `__lsx_vbitseti_d` are the operations being validated.
- `__m128i` stores the input and expected output vectors.
- `ASSERTEQ_64` provides the runtime equality check.
- Immediate literals such as `0x5`, `0x36`, `0x1f`, and `0x2b` are important because they test both ordinary and boundary-style bit positions.

## Control Flow
- `main` is a straight-line list of independent cases.
- Every case writes a raw initial vector, calls a specific `vbitseti` intrinsic with one immediate, and compares the result to a precomputed vector.
- The case mix includes zero vectors, all-ones vectors, patterned payloads, and immediates that should either change a lane or leave already-set bits untouched.

## Dependencies
- Requires `lsxintrin.h` for intrinsic declarations.
- Requires `../simd_correctness_check.h` for assertion helpers.
- Uses the same testsuite build flags as related runtime LSX intrinsic tests: `-mlsx -w -fno-strict-aliasing`.

## Integration Points
- Exercises GCC's handling of LSX intrinsics that encode immediates directly into the generated instruction.
- Acts as a semantic guard for immediate range mapping and per-element bit numbering in the LoongArch backend.

## Risks
- Since immediates are handwritten constants, the main failure mode is a stale or miscomputed expected vector when instruction semantics change or were misunderstood.
- The raw memory writes make the lane layout explicit but also harder to review than elementwise initializers.
- Boilerplate locals unrelated to the active assertions can distract from the actual test intent.

## Test/Build Signals
- Compilation requires LSX support via `-mlsx`.
- The runtime signal is pass/fail on `ASSERTEQ_64`; there are no assembler pattern checks.
- Broad intrinsic coverage inside one file means a single failure can localize regression to one immediate form while still reusing the common harness.
