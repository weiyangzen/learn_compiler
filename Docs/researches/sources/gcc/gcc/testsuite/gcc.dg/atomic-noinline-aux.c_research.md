# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic-noinline-aux.c

## Purpose
Supply a set of generic atomic functions to test the compiler make the calls properly. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is decomposed across 7 helper/test functions.

## Important APIs/Data Structures
Functions under test: short __atomic_load_2(short *p, int i); void __atomic_store_1(char *p, char v, int i); int __atomic_compare_exchange_2(short *p, short *a, short b, int y, int z); char __atomic_fetch_add_1(char *p, char v, int i); short __atomic_fetch_add_2(short *p, short v, int i); unsigned char __atomic_fetch_nand_1(unsigned char *p, unsigned char v, int i); ....

## Control Flow
Defines 7 function(s): __atomic_load_2, __atomic_store_1, __atomic_compare_exchange_2, __atomic_fetch_add_1, __atomic_fetch_add_2, __atomic_fetch_nand_1, __atomic_is_lock_free. Observable branching/iteration constructs: if x1, return x2. Notable operations in the exercised path: __atomic builtins, free.

## Dependencies
Headers included: <stddef.h>, <stdlib.h>, <stdbool.h>, <string.h>. Compiler-specific dependencies: C11/GCC atomic builtins.

## Integration Points
Harness mode: compile. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Memory-lifetime modeling is central here, so analyzer or sanitizer changes can easily flip the expected result. Atomic builtin tests are sensitive to memory-order handling and backend lowering details across targets.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile } */ | /* { dg-options "-w" } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
