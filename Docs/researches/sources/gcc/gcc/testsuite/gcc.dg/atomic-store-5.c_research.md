# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic-store-5.c

## Purpose
This runtime testcase validates `__atomic_store_n` and `__atomic_store` on `__int128_t / 16-byte scalar` values. It checks that both builtin forms exist, accept the supported memory orders for stores, and write the expected data into the destination object.

## Important APIs/Data Structures
- `Atomic object `v` and counter `count` of type `__int128_t / 16-byte scalar`.`
- ``__atomic_store_n` for the scalar-form store builtin.`
- ``__atomic_store` for the generic pointer-to-value form.`
- `Memory orders `RELAXED`, `RELEASE`, and `SEQ_CST`.`

## Control Flow
`main` zeroes the object, increments a local counter, performs scalar-form stores, and verifies the stored value after each call. It then switches to the generic `__atomic_store` form and repeats the same pattern with a pointer to the source value.

## Dependencies
Target/runtime gating comes from `dg-require-effective-target sync_int_128_runtime `. Important harness options: `dg-options "-mcx16" { target { i?86-*-* x86_64-*-* `, `dg-options "-mlsx -mscq" { target { loongarch64-*-* `.

## Integration Points
The file connects builtin semantic checking with the final store lowering path used for scalar and generic atomic stores. The target requirements ensure the backend or libatomic can actually service the width under test. The opening source comment frames the testcase as: Test __atomic routines for existence and proper execution on 16 byte values with each valid memory model..

## Risks
Wide-width variants depend on target capability gating and extra ISA flags. If GCC changes which memory orders are permitted or how wide stores are lowered, this file will catch it.

## Test/Build Signals
The primary harness mode is `dg-do run `.
