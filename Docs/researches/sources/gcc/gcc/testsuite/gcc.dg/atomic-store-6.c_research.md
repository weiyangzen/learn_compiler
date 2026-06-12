# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic-store-6.c

## Purpose
This is a focused runtime regression test for the dedicated `__atomic_store_16` entry point. Unlike the generic store tests, it specifically checks the fixed-width helper that some targets expose for 16-byte atomics.

## Important APIs/Data Structures
- `The width-specific builtin `__atomic_store_16`.`
- `Global `__int128_t i` used as the store destination.`
- ``main` verifies the stored value directly after one call.`

## Control Flow
`main` stores `-1` into the global 128-bit object using `__atomic_store_16`, then immediately compares the resulting value and aborts if the write did not land correctly.

## Dependencies
Target/runtime gating comes from `dg-require-effective-target sync_int_128_runtime `. Important harness options: `dg-options "-mcx16" { target { i?86-*-* x86_64-*-* `, `dg-options "-mlsx -mscq" { target { loongarch64-*-* `.

## Integration Points
The file hits the specialized builtin naming path and the backend/libatomic implementation for 16-byte stores, gated by the same target probes used by other wide-atomic tests. The opening source comment frames the testcase as: { dg-do run }.

## Risks
Because it depends on a width-specific builtin, this testcase is vulnerable to ABI or support-detection regressions that the generic `__atomic_store` path might mask.

## Test/Build Signals
The primary harness mode is `dg-do run `.
