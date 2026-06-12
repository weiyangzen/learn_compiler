# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lsx/lsx-vst.c

## Purpose
This file verifies LSX store intrinsics, both full-vector stores and element stores. It is smaller than the arithmetic tests and focuses on memory side effects rather than arithmetic semantics.

## Important APIs/Data Structures
The tested APIs are `__lsx_vst`, `__lsx_vstx`, `__lsx_vstelm_b`, `__lsx_vstelm_h`, `__lsx_vstelm_w`, and `__lsx_vstelm_d`. Data is carried in `__m128i`, and `ASSERTEQ_64` checks the destination buffers after the store operations.

## Control Flow
`main` initializes one source vector and one destination object per case, performs a store intrinsic, and compares the resulting memory image to an expected vector snapshot. There are separate blocks for full stores and per-element stores.

## Dependencies
The file depends on `<lsxintrin.h>` for store builtin declarations and on `../simd_correctness_check.h` for result checking. It uses the usual `-mlsx -w -fno-strict-aliasing` directive set.

## Integration Points
This test reaches the LSX memory-access builtin expansion path in GCC. The `vstx` and `vstelm_*` calls also check that address-plus-offset and lane-selection operands are accepted and lowered correctly.

## Risks
The test only uses zero offsets, so addressing bugs tied to nonzero displacements are out of scope here. It also validates final memory contents, not the exact instruction sequence emitted.

## Test/Build Signals
Success requires LSX compilation plus correct runtime memory updates. Any bad store result is surfaced through `ASSERTEQ_64` and terminates the test.
