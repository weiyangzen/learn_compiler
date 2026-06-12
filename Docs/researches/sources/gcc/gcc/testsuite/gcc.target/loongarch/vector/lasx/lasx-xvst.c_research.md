# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-xvst.c

## Purpose
This file is a focused runtime test for LASX store operations. It checks both full-vector stores (`xvst`, `xvstx`) and element stores (`xvstelm_b`, `xvstelm_h`, `xvstelm_w`, `xvstelm_d`) by writing known vector content into memory and comparing the observed memory image against an expected buffer.

## Important APIs/Data Structures
- `__lasx_xvst` and `__lasx_xvstx`: full-vector store intrinsics.
- `__lasx_xvstelm_b`, `__lasx_xvstelm_h`, `__lasx_xvstelm_w`, `__lasx_xvstelm_d`: element-store intrinsics by lane width.
- `__m256i`: source vector, destination buffer, and expected buffer container.
- `ASSERTEQ_64`: used to compare the post-store memory image with the expected vector-shaped buffer.

## Control Flow
`main()` contains six small test blocks. Each block:
1. Initializes `__m256i_op0` with a known 256-bit pattern.
2. Clears the destination buffer.
3. For element tests, sets the expected memory image to contain only the targeted extracted element in the low bytes.
4. Executes one store intrinsic.
5. Checks memory contents with `ASSERTEQ_64`.

There are 6 assertions total: one each for `xvst`, `xvstx`, and the four `xvstelm_*` widths.

## Dependencies
- `../simd_correctness_check.h`
- `<lasxintrin.h>`
- GCC testsuite flags `-mlasx -w -fno-strict-aliasing`

## Integration Points
- Provides runtime semantic coverage for store intrinsics that are only compile-scanned in `lasx-xvstelm.c`.
- Exercises pointer-based memory side effects, which complements arithmetic tests that only inspect returned vectors.
- Uses the same harness as sibling LASX tests, but here the compared object is effectively the memory destination after an intrinsic call.

## Risks
- The file only tests zero offset stores, so address-offset behavior is only indirectly covered through `xvstx` with offset `0x0`.
- Element-store coverage is one example per width, which is enough for smoke/regression testing but not enough to explore every lane index or alignment case.
- Because the destination is another vector object reused as a buffer, the test assumes the local layout is suitable for observing raw stored bytes.

## Test/Build Signals
- Build signal: must compile with LASX enabled.
- Runtime signal: all 6 equality checks must pass.
- Behavioral signal: this file is the only one in the subset that validates memory writes directly rather than pure returned-vector semantics.
