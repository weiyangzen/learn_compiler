# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/gomp/target-device.c

## Purpose
Checks OpenMP device-clause handling for SVE objects and pointers. It distinguishes invalid variable-length SVE uses in `use_device_ptr`, `is_device_ptr`, `use_device_addr`, and `has_device_addr` from valid fixed-width wrapper typedefs created with `arm_sve_vector_bits`.

## Important APIs/data structures
Visible helpers or generated entry points include target_device_ptr_vla, use_device_ptr, map, is_device_ptr, svld1_s32, svadd_s32_z, svaddv_s32, svptrue_b32, target_device_addr_vla, use_device_addr, target_has_device_addr_vla, has_device_addr, arm_sve_vector_bits, target_device_ptr_vls, and 2 more. Key macros include N, FIXED_ATTR. Header dependencies visible in the file are <arm_sve.h>. OpenMP forms exercised directly here are parallel for, target data use, target is, target has.

## Control flow
Control flow is simple but clause-heavy. The file sets up arrays or globals, enters one or two OpenMP target regions, performs a small amount of SVE work, and relies on inline `dg-error` markers or post-region comparisons to distinguish accepted and rejected cases.

## Dependencies
The test depends on the GCC DejaGnu harness through `dg-do`, `dg-options`, and `dg-final` directives. It includes <arm_sve.h>. `arm_sve.h` provides the ACLE SVE types and intrinsics being validated. OpenMP parsing and mapping diagnostics are part of the contract because the file is built with `-fopenmp`.

## Integration points
Integration is primarily with the OpenMP front end and offload mapping rules, plus the AArch64 SVE type system. The file also reaches into ACLE builtin expansion because the target-region bodies contain real `svst1_*`, `svld1_*`, `svadd_*`, and predicate operations.

## Risks
The risk here is primarily front-end semantic drift: sizeless SVE types might accidentally become mappable in clauses where OpenMP still forbids them, or valid fixed-size wrappers might be rejected along with the invalid raw ACLE types.

## Test/build signals
`dg-do`: compile. `dg-options`: "-msve-vector-bits=256 -fopenmp -O2". Expected diagnostics: 5 inline `dg-error` marker(s). The file is mainly a compile-time semantic regression without a separate runtime harness.
