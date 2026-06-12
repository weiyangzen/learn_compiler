# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-arith-overflow-1.c

## Purpose
Test exercising invalid calls to arithmetic overflow checking built-ins, including PR c/71392 - SEGV calling integer overflow built-ins with a null pointer, (issuing a warning for such invocations). The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is driven through builtins such as `__builtin_add_overflow`, `__builtin_add_overflow_p`, `__builtin_mul_overflow`, `__builtin_mul_overflow_p`, among others.

## Important APIs and Data Structures
- Functions under test: `generic_0`, `generic_1`, `generic_2`, `generic_3`, `generic_4`, `generic_wrong_type`, `typed_0`, `typed_1`.
- Builtin entry points: `__builtin_add_overflow`, `__builtin_add_overflow_p`, `__builtin_mul_overflow`, `__builtin_mul_overflow_p`, `__builtin_op_overflow`, `__builtin_sadd_overflow`, `__builtin_saddl_overflow`, `__builtin_saddll_overflow`, plus additional builtin variants.
- Named types or declarations that carry the scenario: `enum pointer`, `enum E`.
- File-scope state worth noticing: `enum E { e0 = 0, e1 = 1 };`.

## Control Flow
The file is mostly a catalogue of call forms. Each expression is meant to trigger a specific front-end diagnostic about arity, typing, qualifiers, or constant-expression handling rather than to produce a runnable program.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-additional-options "-Wnonnull" }`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/builtin-arith-overflow-1.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `int x = __builtin_add_overflow ();	/* { dg-error "too few arguments to function" } */`; `x += __builtin_sub_overflow ();	/* { dg-error "too few arguments to function" } */`; `x += __builtin_mul_overflow ();	/* { dg-error "too few arguments to function" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-additional-options "-Wnonnull" }`.
- Diagnostic expectations: `int x = __builtin_add_overflow ();	/* { dg-error "too few arguments to function" } */`; `x += __builtin_sub_overflow ();	/* { dg-error "too few arguments to function" } */`; `x += __builtin_mul_overflow ();	/* { dg-error "too few arguments to function" } */`; `x += __builtin_add_overflow_p ();	/* { dg-error "too few arguments to function" } */`.
