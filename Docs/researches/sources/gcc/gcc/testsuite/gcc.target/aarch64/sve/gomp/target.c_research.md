# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/gomp/target.c

## Purpose
Provides broad OpenMP offload coverage for SVE values under `target`, `target parallel`, `target parallel loop`, `target simd`, `target teams`, `target teams loop`, `target teams distribute`, and `target teams distribute simd`. The file is structured to show that variable-length ACLE SVE types must be rejected in target regions and map clauses, while fixed-size `arm_sve_vector_bits` typedefs remain mappable.

## Important APIs/data structures
Visible helpers or generated entry points include arm_sve_vector_bits, target_vla1, svst1_s32, svptrue_b32, svadd_s32_z, target_data_map_1_vla1, map, target_data_map_2_vla1, svindex_s32, target_map_data_enter_exit_vla1, target_map_data_alloc_update_vla1, from, target_vls1, target_data_map_1_vls1, and 73 more. Key macros include N, FIXED_ATTR. Header dependencies visible in the file are <arm_sve.h>. OpenMP forms exercised directly here are target, target map, target enter data map, target exit data map, target data map, target update from, target parallel, target parallel map, target parallel loop, target parallel loop map, target simd, target simd map, and 8 more.

## Control flow
The file is organized as a matrix of nearly identical function families. Each family tests one OpenMP target construct, first with raw sizeless `svint32_t`/`svbool_t` values that should fail, then with fixed-size `v8si`/`v8bi` typedefs that should pass. Within each function the loop body stores vectors, forms `svadd_s32_z` results, and sometimes updates the value again with `svindex_s32` in a follow-up target region.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <arm_sve.h>. `arm_sve.h` provides the ACLE SVE types and intrinsics being validated. OpenMP parsing and mapping diagnostics are part of the contract because the file is built with `-fopenmp`.

## Integration points
Integration is primarily with the OpenMP front end and offload mapping rules, plus the AArch64 SVE type system. The file also reaches into ACLE builtin expansion because the target-region bodies contain real `svst1_*`, `svld1_*`, `svadd_*`, and predicate operations.

## Risks
The risk here is primarily front-end semantic drift: sizeless SVE types might accidentally become mappable in clauses where OpenMP still forbids them, or valid fixed-size wrappers might be rejected along with the invalid raw ACLE types.

## Test/build signals
`dg-do`: compile. `dg-options`: "-msve-vector-bits=256 -fopenmp -O2". Expected diagnostics: 2 inline `dg-error` marker(s). The file is mainly a compile-time semantic regression without a separate runtime harness.
