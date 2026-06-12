# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-has-attribute.c

## Purpose
Verify __builtin_has_attribute error handling. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is driven through builtins such as `__builtin_has_attribute`.

## Important APIs and Data Structures
- Functions under test: `test_bad_arguments`, `test_invalid_arguments`.
- Builtin entry points: `__builtin_has_attribute`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `typedef b`, `typedef CA2`.
- File-scope state worth noticing: `int b;`.

## Control Flow
Control flow is declaration-driven. Helper macros expand into compile-time queries, and the compiler front end is expected to accept or reject each query without needing a meaningful runtime path.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-Wall -ftrack-macro-expansion=0" }  */`.
- Target gating matters: `/* { dg-error "expected .,." "missing comma" { target *-*-* } .-1 } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/builtin-has-attribute.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `b = __builtin_has_attribute ();            /* { dg-error "expected \(primary-\)?expression|expected .,." } */`; `b = __builtin_has_attribute (1);           /* { dg-error "expected .,." } */`; `b = __builtin_has_attribute (void);        /* { dg-error "expected .,." } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `{ dg-options "-Wall -ftrack-macro-expansion=0" }  */`.
- Diagnostic expectations: `b = __builtin_has_attribute ();            /* { dg-error "expected \(primary-\)?expression|expected .,." } */`; `b = __builtin_has_attribute (1);           /* { dg-error "expected .,." } */`; `b = __builtin_has_attribute (void);        /* { dg-error "expected .,." } */`; `b = __builtin_has_attribute (foo);         /* { dg-error ".foo. \(undeclared|was not declared\)" } */`.
- Target gating: `/* { dg-error "expected .,." "missing comma" { target *-*-* } .-1 } */`.
