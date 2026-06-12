# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic-op-5.c

## Purpose
This is a runtime conformance test for GCC's low-level `__atomic` arithmetic and bitwise builtins on `__int128_t` values. It checks both return-value conventions and the final stored value across every valid memory order that the builtins accept.

## Important APIs/Data Structures
- `Atomic state globals `v`, `count`, `res`, and constant `init` typed as `__int128_t`.`
- ``__atomic_fetch_add/sub/and/nand/xor/or` and `__atomic_add/sub/and/nand/xor/or_fetch`.`
- `All six builtin memory-order constants from `__ATOMIC_RELAXED` through `__ATOMIC_SEQ_CST`.`
- `Helper functions such as `test_fetch_add`, `test_add_fetch`, and `test_or` that isolate each operation family.`

## Control Flow
`main` executes a long sequence of helper functions. Each helper initializes the shared scalar, performs one builtin repeatedly with different memory orders, and aborts immediately if the observed old value or new value deviates from the expected progression; the file therefore validates fetch-before-update forms, update-and-fetch forms, and side-effect-only operator forms separately.

## Dependencies
Target/runtime gating comes from `dg-require-effective-target sync_int_128_runtime `. Important harness options: `dg-options "-mcx16" { target { i?86-*-* x86_64-*-* `, `dg-options "-mlsx -mscq" { target { loongarch64-*-* `.

## Integration Points
The file exercises the C front end's typing for `__atomic` builtins, the middle end's expansion of memory-order arguments, and target or libatomic support for wide atomics. Its `dg-require-effective-target` gate keeps it tied to the backend capability probes used across the GCC testsuite. The opening source comment frames the testcase as: Test __atomic routines for existence and proper execution on 16 byte values with each valid memory model..

## Risks
The test is sensitive to targets that only emulate wide atomics or require extra ISA options. Backend changes that alter support detection, or regress wide-value lowering, will break this file even though the C source itself is simple.

## Test/Build Signals
The primary harness mode is `dg-do run `.
