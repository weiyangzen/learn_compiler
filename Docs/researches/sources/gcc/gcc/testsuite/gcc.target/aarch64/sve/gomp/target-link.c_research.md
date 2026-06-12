# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/gomp/target-link.c

## Purpose
Covers `#pragma omp declare target link` with SVE-backed globals. The test demonstrates that fixed-size bridged SVE typedefs can participate in OpenMP linkage, while raw `svint32_t` objects are rejected because they are sizeless and therefore not mappable.

## Important APIs/data structures
Visible helpers or generated entry points include arm_sve_vector_bits, link, one_get_inc2_local_vec_vls, map, svadd_s32_z, svptrue_b32, svcmpne_s32, svptest_any, one_get_inc3_global_vec_vls. Key macros include N, FIXED_ATTR. Header dependencies visible in the file are <arm_sve.h>. OpenMP forms exercised directly here are declare target link, target map.

## Control flow
Control flow is simple but clause-heavy. The file sets up arrays or globals, enters one or two OpenMP target regions, performs a small amount of SVE work, and relies on inline `dg-error` markers or post-region comparisons to distinguish accepted and rejected cases.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <arm_sve.h>. `arm_sve.h` provides the ACLE SVE types and intrinsics being validated. OpenMP parsing and mapping diagnostics are part of the contract because the file is built with `-fopenmp`.

## Integration points
Integration is primarily with the OpenMP front end and offload mapping rules, plus the AArch64 SVE type system. The file also reaches into ACLE builtin expansion because the target-region bodies contain real `svst1_*`, `svld1_*`, `svadd_*`, and predicate operations.

## Risks
The risk here is primarily front-end semantic drift: sizeless SVE types might accidentally become mappable in clauses where OpenMP still forbids them, or valid fixed-size wrappers might be rejected along with the invalid raw ACLE types.

## Test/build signals
`dg-do`: compile. `dg-options`: "-msve-vector-bits=256 -fopenmp -O2". Expected diagnostics: 2 inline `dg-error` marker(s). The file is mainly a compile-time semantic regression without a separate runtime harness.
