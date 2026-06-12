# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-convertvector-1.c

## Purpose
Exercises `__builtin_convertvector` diagnostics or code generation. The interesting compiler surface is driven through builtins such as `__builtin_convertvector`.

## Important APIs and Data Structures
- Functions under test: `foo`.
- Builtin entry points: `__builtin_convertvector`.
- Attribute-related surface: `__attribute__`.

## Control Flow
Execution is split across helper routines and `main`, but the helpers exist primarily to keep the tested compiler behavior visible and stable under optimization.

## Dependencies
- The file has minimal explicit dependencies beyond the default GCC testsuite harness.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/builtin-convertvector-1.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `__builtin_convertvector (*y, v8si);	/* { dg-error "number of elements of the first argument vector and the second argument vector type should be the same" } */`; `__builtin_convertvector (*x, v4di);	/* { dg-error "number of elements of the first argument vector and the second argument vector type should be the same" } */`; `__builtin_convertvector (*x, int);	/* { dg-error "second argument must be an integer or floating vector type" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode is not explicitly declared in the file-level directives.
- Diagnostic expectations: `__builtin_convertvector (*y, v8si);	/* { dg-error "number of elements of the first argument vector and the second argument vector type should be the same" } */`; `__builtin_convertvector (*x, v4di);	/* { dg-error "number of elements of the first argument vector and the second argument vector type should be the same" } */`; `__builtin_convertvector (*x, int);	/* { dg-error "second argument must be an integer or floating vector type" } */`; `__builtin_convertvector (z, v4di);	/* { dg-error "first argument must be an integer or floating vector" } */`.
