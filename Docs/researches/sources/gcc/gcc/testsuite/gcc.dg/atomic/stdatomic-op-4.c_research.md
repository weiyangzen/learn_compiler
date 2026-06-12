# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/stdatomic-op-4.c

## Purpose
This runtime test covers the standard fetch-operation API on `long long` atomics. It verifies both the returned previous value and the final stored state for arithmetic and bitwise operations across all valid memory orders.

## Important APIs/Data Structures
- `_Atomic `long long` object `v` with helpers `count`, `res`, and `init`.`
- ``atomic_fetch_add/sub/and/xor/or[_explicit]` and the default-order variants.`
- `Helpers `test_fetch_add`, `test_fetch_sub`, `test_fetch_and`, `test_fetch_xor`, and `test_fetch_or`.`

## Control Flow
Each helper initializes the atomic object to a known value, performs the chosen fetch operation under relaxed, consume, acquire, release, acq_rel, seq_cst, and default ordering where applicable, and aborts if any returned old value is wrong. `main` runs every helper in sequence.

## Dependencies
Headers/modules used directly: `<stdatomic.h>` Important harness options: `dg-options "-std=c11 -pedantic-errors" `.

## Integration Points
The file validates the `stdatomic.h` surface on top of the same underlying read-modify-write machinery used by GCC for language-level atomic operators. The opening source comment frames the testcase as: Test atomic_fetch routines for existence and proper execution on 8-byte values with each valid memory model..

## Risks
Read-modify-write operations are sensitive to width-specific lowering and memory-order validation. A failure here can come from wrong arithmetic, wrong return-value convention, or illegal order handling.

## Test/Build Signals
The primary harness mode is `dg-do run `.
