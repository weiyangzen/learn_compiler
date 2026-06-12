# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-clear-padding-2.c

## Purpose
PR middle-end/97943. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is driven through builtins such as `__builtin_clear_padding`.

## Important APIs and Data Structures
- Functions under test: `foo`.
- Builtin entry points: `__builtin_clear_padding`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `struct S`, `struct T`, `union U`, `struct V`.
- File-scope state worth noticing: `struct T { int a; struct S b; };`; `union U { int a; struct S b; };`; `struct V { int a; union U b; };`.

## Control Flow
There is effectively no runtime path. The compiler validates each call site to `__builtin_clear_padding`, and the surrounding declarations are arranged to expose incomplete types, flexible array members, or const-qualified storage.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/builtin-clear-padding-2.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `__builtin_clear_padding (s);	/* { dg-error "flexible array member '(S::)?b' does not have well defined padding bits for '__builtin_clear_padding'" } */`; `__builtin_clear_padding (t);	/* { dg-error "flexible array member '(S::)?b' does not have well defined padding bits for '__builtin_clear_padding'" } */`; `__builtin_clear_padding (u);	/* { dg-error "flexible array member '(S::)?b' does not have well defined padding bits for '__builtin_clear_padding'" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-options "" } */`.
- Diagnostic expectations: `__builtin_clear_padding (s);	/* { dg-error "flexible array member '(S::)?b' does not have well defined padding bits for '__builtin_clear_padding'" } */`; `__builtin_clear_padding (t);	/* { dg-error "flexible array member '(S::)?b' does not have well defined padding bits for '__builtin_clear_padding'" } */`; `__builtin_clear_padding (u);	/* { dg-error "flexible array member '(S::)?b' does not have well defined padding bits for '__builtin_clear_padding'" } */`; `__builtin_clear_padding (v);	/* { dg-error "flexible array member '(S::)?b' does not have well defined padding bits for '__builtin_clear_padding'" } */`.
