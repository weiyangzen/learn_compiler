# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic-op-optimize.c

## Purpose
This target-specific optimization test checks that two degenerate atomic read-modify-write operations are recognized as plain exchanges on x86. The backend should emit `xchg` rather than synthesizing a compare-exchange retry loop.

## Important APIs/Data Structures
- ``f` calls `__atomic_fetch_and (&x, 0, __ATOMIC_RELAXED)`.`
- ``g` calls `__atomic_fetch_or (&x, -1, __ATOMIC_RELAXED)`.`
- `Two `dg-final` assembler scans check for `xchg` and absence of `cmpxchg`.`

## Control Flow
The file compiles two tiny functions, then inspects the emitted assembly. Success means exactly two `xchg` instructions appear and no `cmpxchg` appears in the output.

## Dependencies
Target/runtime gating comes from `dg-require-effective-target sync_int_long `.

## Integration Points
It validates a lowering decision in the x86 backend after the generic atomic builtins have been represented in GCC IR. The test therefore connects frontend builtin semantics to machine-description pattern selection. The opening source comment frames the testcase as: Both these atomic operations should be optimized to an exchange operation. Test that it at happens on x86 by making sure there are 2 xchg's and no compare_exchange loop..

## Risks
This file is brittle by design: it depends on exact mnemonic selection, target pattern names, and the chosen optimization strategy. Legitimate backend refactors can require updating the scan expectations.

## Test/Build Signals
The primary harness mode is `dg-do compile { target { i?86-*-* x86_64-*-* `. It also uses 2 `dg-final` scan(s) to check GIMPLE, tree-dump, or assembler output.
