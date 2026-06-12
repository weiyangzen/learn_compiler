# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-clear-padding-1.c

## Purpose
PR libstdc++/88101. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is driven through builtins such as `__builtin_clear_padding`.

## Important APIs and Data Structures
- Functions under test: `foo`.
- Builtin entry points: `__builtin_clear_padding`.
- Named types or declarations that carry the scenario: `struct S`, `struct T`.
- File-scope state worth noticing: `struct S;`; `struct T { char a; long long b; };`.

## Control Flow
There is effectively no runtime path. The compiler validates each call site to `__builtin_clear_padding`, and the surrounding declarations are arranged to expose incomplete types, flexible array members, or const-qualified storage.

## Dependencies
- The file has minimal explicit dependencies beyond the default GCC testsuite harness.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/builtin-clear-padding-1.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `__builtin_clear_padding ();		/* { dg-error "too few arguments to function '__builtin_clear_padding'" } */`; `__builtin_clear_padding (1);		/* { dg-error "argument 1 in call to function '__builtin_clear_padding' does not have pointer type" } */`; `__builtin_clear_padding (&p, 1);	/* { dg-error "too many arguments to function '__builtin_clear_padding'" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode: `compile`.
- Diagnostic expectations: `__builtin_clear_padding ();		/* { dg-error "too few arguments to function '__builtin_clear_padding'" } */`; `__builtin_clear_padding (1);		/* { dg-error "argument 1 in call to function '__builtin_clear_padding' does not have pointer type" } */`; `__builtin_clear_padding (&p, 1);	/* { dg-error "too many arguments to function '__builtin_clear_padding'" } */`; `__builtin_clear_padding (&p, &p);	/* { dg-error "too many arguments to function '__builtin_clear_padding'" } */`.
