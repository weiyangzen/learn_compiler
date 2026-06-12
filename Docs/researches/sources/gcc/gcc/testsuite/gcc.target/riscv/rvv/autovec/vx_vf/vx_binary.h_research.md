# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vx_vf/vx_binary.h

## Purpose
This header is the central integer vector-scalar template library for the RVV `vx_vf` autovectorization tests. It defines the generated loop shapes, helper functions, saturating arithmetic models, average models, comparison forms, and merge pattern used across the `vx-*`, `vx-fixed-vxrm-*`, and `vx-merge-*` compile-only test drivers.

## Important APIs/data structures
The API is organized into several macro families: direct binary generators (`DEF_VX_BINARY_CASE_0`, `DEF_VX_BINARY_REVERSE_CASE_0`), unrolled loop generators (`DEF_VX_BINARY_CASE_1` with `VX_BINARY_BODY_X4` through `VX_BINARY_BODY_X128`), function-based generators (`DEF_VX_BINARY_CASE_2` and `DEF_VX_BINARY_CASE_3`), helper functions for max/min and saturating add/sub, averaging helpers including conditional `__int128` support under `HAS_INT128`, bundle macros `TEST_BINARY_VX_SIGNED_0` and `TEST_BINARY_VX_UNSIGNED_0`, and the merge helper `DEF_VX_MERGE_0`. The file also exposes the long-lived macro aliases spelled `*_WARP`, which is a consistent internal typo rather than a separate concept.

## Control flow
All control flow is macro-generated. Straight-line case-0 loops model simple `in[i] OP x` or `x OP in[i]` behavior, case-1 loops mutate a temporary scalar and execute unrolled lane pairs to stress code-shape-sensitive vectorization, and case-2/case-3 loops call helper functions so compile tests can check whether GCC recognizes higher-level scalar idioms like min/max, saturation, and averaging as RVV `vx` instructions. `DEF_VX_MERGE_0` is the special-case branchy loop that alternates between a scalar lane fill and a copied input lane.

## Dependencies
The direct include is `stdint.h`. The header also depends on RV64-only `__int128` availability when `__riscv_xlen == 64`, and it is designed to be paired with external test drivers that choose a scalar type, a cost model, and the particular macro bundle to instantiate.

## Integration points
This file underpins every listed integer `vx` compile test: `vx-1` through `vx-6` instantiate different subsets or unroll factors, `vx-merge-*` use the merge helper, and `vx-fixed-vxrm-*` rely on related RVV codegen expectations in the same folder even though they include a different helper header. It is effectively the shared code-model layer that GCC's assembler scans are validating.

## Risks
Because most users only see the small driver files, subtle contract details live here: signed versus unsigned saturation helpers differ, average helpers widen to larger scalar types, and availability of 128-bit fallbacks changes with `__riscv_xlen`. The heavy macro layer also makes scan-based regressions brittle, since a tiny text change in a helper can alter code shape across dozens of compile-only tests at once.

## Test/build signals
This header carries no direct `dg-*` lines. Its validation signal is the aggregate behavior of all downstream compile-only tests, which scan generated assembly for instructions like `vadd.vx`, `vdivu.vx`, `vmax.vx`, `vaadd.vx`, and `vmerge.vx` or explicitly assert those instructions are absent under higher cost settings.
