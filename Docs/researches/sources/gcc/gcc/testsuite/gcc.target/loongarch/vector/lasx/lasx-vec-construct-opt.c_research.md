# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/lasx-vec-construct-opt.c

## Purpose
This test checks optimization quality for constant-shape vector construction on LASX. It ensures GCC prefers replication and interleave instructions over redundant element insertion sequences.

## Important APIs/Data Structures
- `<lasxintrin.h>` supplies LASX vector types `v4i64`, `v8i32`, `v16i16`, `v32i8`, `v4f64`, and `v8f32`.
- External scalar pointers `x_di`, `x_si`, `x_hi`, `x_qi`, `y_df`, and `y_sf` feed vector constructors.
- Functions `vec_construct_v4i64`, `vec_construct_v8i32`, `vec_construct_v16i16`, `vec_construct_v32i8`, `vec_construct_v4f64`, and `vec_construct_v8f32`.

## Control Flow
Each function constructs a vector literal from repeated or paired scalar loads and returns it. The source is intentionally written so the optimizer can detect replicated elements or paired-lane patterns and lower them with `xvldrepl`, `xvreplgr2vr.*`, `vilvl.d`, or `xvilvl.w` instead of repeated insertions.

## Dependencies
- `-mlasx -O3`.
- GCC vector constructor optimization passes.
- LASX backend instruction selection for replication and interleave operations.

## Integration Points
- Connects front-end vector literal construction to backend shuffle/replication idioms.
- Helps prevent regressions where legal codegen remains correct but emits unnecessarily long insertion chains.

## Risks
- The file checks instruction presence and absence heuristically, not value correctness.
- It depends on specific optimization strategies, so equally valid but differently shaped codegen could require test updates.

## Test/Build Signals
- Negative scans reject `vinsgr2vr.*`, `vori.b`, and `vextrins.*` in specific functions.
- Positive scans require one use of `xvldrepl.d`, `xvreplgr2vr.{w,h,b}`, `vilvl.d`, and `xvilvl.w` as appropriate.
