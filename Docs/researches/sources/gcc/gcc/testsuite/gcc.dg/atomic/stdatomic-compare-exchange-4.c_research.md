# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/stdatomic-compare-exchange-4.c

## Purpose
This runtime test validates standard compare-exchange semantics on `long long` atomics, covering both strong and weak forms as well as explicit and default memory-order APIs. The source comment still says "2-byte values" in files 3 and 4, but the actual atomic object types are `int` and `long long`.

## Important APIs/Data Structures
- `_Atomic `long long` object `v` plus `expected`, `desired`, `max`, and `zero` scratch values.`
- ``atomic_compare_exchange_strong[_explicit]` and `atomic_compare_exchange_weak[_explicit]`.`
- `Success and failure memory orders spanning relaxed, acquire, release, acq_rel, and seq_cst.`

## Control Flow
`main` runs a sequence of successful and failing compare-exchange operations. After each call it checks both the boolean success result and the value written back through `expected`, which is the key observable behavior for failed compare-exchange operations.

## Dependencies
Headers/modules used directly: `<stdatomic.h>` Important harness options: `dg-options "-std=c11 -pedantic-errors" `.

## Integration Points
The file exercises the standard `<stdatomic.h>` API surface and the backend lowering GCC uses for compare-exchange loops or direct CAS instructions. The opening source comment frames the testcase as: Test atomic_compare_exchange routines for existence and proper execution on 2-byte values with each valid memory model..

## Risks
Compare-exchange is one of the most semantically dense atomic operations. Bugs can surface as wrong boolean results, wrong `expected` updates, or invalid memory-order handling.

## Test/Build Signals
The primary harness mode is `dg-do run `.
