# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/advsimd-intrinsics/vstX_lane.c

## Purpose
This runtime-style AdvSIMD conformance test validates lane forms of `vst2`, `vst3`, and `vst4`, including wide variants and multiple element families. It builds expected chunked store images up front and checks that the lane store writes only the intended lane data into each interleaved result buffer.

## Important APIs/Data Structures
Important pieces are the large `expected_st2_*`, `expected_st3_*`, and `expected_st4_*` reference arrays; the `exec_vstX_lane` driver; macro families such as `DECL_VSTX_LANE`, `TEST_VSTX_LANE`, and `TEST_EXTRA_CHUNK`; and the `vldX*_lane_*` / `vstX*_lane_*` intrinsics pulled from `<arm_neon.h>`. Headers/templates referenced: `<arm_neon.h>`; `"arm-neon-ref.h"`; `"compute-ref-data.h"`. Locally visible functions: `exec_vstX_lane`; `main`. Key macros: `DECL_VSTX_LANE`; `TEST_VSTX_LANE`; `TEST_EXTRA_CHUNK`; `DECL_ALL_VSTX_LANE_NO_FP16`; `DECL_ALL_VSTX_LANE`; `DUMMY_ARRAY`; `TEST_ALL_VSTX_LANE_NO_FP16`; `TEST_ALL_VSTX_LANE`; `TEST_ALL_EXTRA_CHUNKS_NO_FP16`; `TEST_ALL_EXTRA_CHUNKS`. Notable builtin/intrinsic calls: `__builtin_memcpy`.

## Control Flow
`main` calls `exec_vstX_lane`, which allocates per-type vector arrays, loads source vectors from dedicated lane buffers, executes the lane stores, copies the relevant chunk out of oversized temporary result buffers, and then compares those slices against the expected reference tables for chunk 0 and the later chunks.

## Dependencies
The file depends on `<arm_neon.h>` plus the local test headers `arm-neon-ref.h` and `compute-ref-data.h`. FP16 and MFLOAT8 coverage is controlled by preprocessor guards inside this file rather than by external runtime plumbing. Local integration files named by this source: `arm-neon-ref.h`; `compute-ref-data.h`.

## Integration Points
It integrates with the shared AArch64 AdvSIMD intrinsic harness used throughout this directory: reference-value macros, `clean_results`, and `CHECK*` helpers are all assumed by name. On the compiler side it exercises the ACLE intrinsic mapping for structured lane loads/stores.

## Risks
The test is macro-dense and easy to break with seemingly harmless naming changes. Because the expectations are chunk-oriented and manually encoded, mismatches can come from buffer-copy logic, reference-table drift, or intrinsic lowering regressions.

## Test/Build Signals
The file has little or no local DejaGnu metadata; its role is mainly as a helper/include body consumed by other tests.
