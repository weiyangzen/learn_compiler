# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic/stdatomic-vm.c

## Purpose
This runtime test verifies that atomic operations on variably modified types evaluate side-effecting address expressions exactly once per call. It is a semantic test for expression evaluation order around `_Atomic` VM types.

## Important APIs/Data Structures
- `Atomic pointers to variably modified array types, including `int (*_Atomic p)[s]` and `int (*_Atomic *q)[s]`.`
- `Side-effecting helper `func()` increments global `count` each time the pointer expression is evaluated.`
- `Standard atomic store, load, exchange, and compare-exchange APIs on VM-type expressions.`

## Control Flow
`main` first checks `kill_dependency (++p)` on an atomic pointer, then repeatedly calls store, load, exchange, and compare-exchange operations through `q + func()`. After each call it checks `count` so duplicated or elided evaluation of `func()` would be visible immediately.

## Dependencies
Headers/modules used directly: `<stdatomic.h>` Important harness options: `dg-options "-std=c11 -pedantic-errors" `.

## Integration Points
The file exercises the front end's treatment of variably modified types and side effects, while still forcing the standard atomic library interface to lower those expressions correctly. The opening source comment frames the testcase as: Test atomic operations on expressions of variably modified type with side effects..

## Risks
VM types and side-effecting operands are both easy to mishandle during gimplification. This is a high-value regression test for accidental double evaluation.

## Test/Build Signals
The primary harness mode is `dg-do run `.
