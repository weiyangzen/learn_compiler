# Research: sources/gcc/gcc/testsuite/gcc.dg/atomic-compare-exchange-5.c

## Purpose
Test __atomic routines for existence and proper execution on 16 byte values with each valid memory model. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The test is mostly declaration-driven and relies on compile-time constraints rather than a runtime path.

## Important APIs/Data Structures
File-scope objects or static assertions: __int128_t v = 0; __int128_t expected = 0; __int128_t max = ~0; __int128_t desired = ~0; __int128_t zero = 0. External interfaces referenced: extern void abort(void).

## Control Flow
Observable branching/iteration constructs: if x24, return x1. Notable operations in the exercised path: __atomic builtins, abort.

## Dependencies
Compiler-specific dependencies: C11/GCC atomic builtins. Some behavior is delegated to external declarations supplied by libc, auxiliary test objects, or target runtime hooks.

## Integration Points
Harness mode: run. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Atomic builtin tests are sensitive to memory-order handling and backend lowering details across targets.

## Test/Build Signals
Relevant directives/comments: /* { dg-do run } */ | /* { dg-require-effective-target sync_int_128_runtime } */ | /* { dg-options "-mcx16" { target { i?86-*-* x86_64-*-* } } } */ | /* { dg-options "-mlsx -mscq" { target { loongarch64-*-* } } } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=1, option-blocks=2, skip-rules=0. Runtime mismatches are converted into hard failures via `abort()`.
