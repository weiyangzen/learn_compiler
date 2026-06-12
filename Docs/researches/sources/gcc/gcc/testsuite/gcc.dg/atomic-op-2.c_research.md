# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic-op-2.c

## Purpose
Test __atomic routines for existence and proper execution on 2 byte values with each valid memory model. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is decomposed across 19 helper/test functions.

## Important APIs/Data Structures
Functions under test: void test_fetch_add(); void test_fetch_sub(); void test_fetch_and(); void test_fetch_nand(); void test_fetch_xor(); void test_fetch_or(); .... File-scope objects or static assertions: short v, count, res; const short init = ~0. External interfaces referenced: extern void abort(void).

## Control Flow
Defines 19 function(s): test_fetch_add, test_fetch_sub, test_fetch_and, test_fetch_nand, test_fetch_xor, test_fetch_or, test_add_fetch, test_sub_fetch, plus 11 more. Observable branching/iteration constructs: if x108, return x1. Notable operations in the exercised path: __atomic builtins, abort.

## Dependencies
Compiler-specific dependencies: C11/GCC atomic builtins. Some behavior is delegated to external declarations supplied by libc, auxiliary test objects, or target runtime hooks.

## Integration Points
Harness mode: run. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Atomic builtin tests are sensitive to memory-order handling and backend lowering details across targets.

## Test/Build Signals
Relevant directives/comments: /* { dg-do run } */ | /* { dg-require-effective-target sync_char_short } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=1, option-blocks=0, skip-rules=0. Runtime mismatches are converted into hard failures via `abort()`.
