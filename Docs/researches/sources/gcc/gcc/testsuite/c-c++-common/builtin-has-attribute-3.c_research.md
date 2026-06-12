# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-has-attribute-3.c

## Purpose
Verify __builtin_has_attribute return value for functions. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is driven through builtins such as `__builtin_abort`, `__builtin_has_attribute`.

## Important APIs and Data Structures
- Functions under test: `fnoreturn`, `test_aligned`, `test_alloc_align`, `test_alloc_size_malloc`, `test_alias`, `test_cold_hot`, `test_const_leaf_pure`, `test_ctor_dtor`.
- Builtin entry points: `__builtin_abort`, `__builtin_has_attribute`.
- Attribute-related surface: `__attribute__`.

## Control Flow
Control flow is declaration-driven. Helper macros expand into compile-time queries, and the compiler front end is expected to accept or reject each query without needing a meaningful runtime path.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-Wall -ftrack-macro-expansion=0" }`; `{ dg-options "-Wall -Wno-narrowing -Wno-unused-local-typedefs -ftrack-macro-expansion=0" { target c++ } }`; `{ dg-additional-options "-DSKIP_ALIAS" { target { { *-*-darwin* hppa*-*-hpux } || { ! alias } } } }`.
- Target gating matters: `{ dg-options "-Wall -Wno-narrowing -Wno-unused-local-typedefs -ftrack-macro-expansion=0" { target c++ } }`; `{ dg-additional-options "-DSKIP_ALIAS" { target { { *-*-darwin* hppa*-*-hpux } || { ! alias } } } }`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/builtin-has-attribute-3.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `A (0, fnone, aligned (0));            /* { dg-warning "requested alignment .0. is not a positive power of 2" } */`; `A (0, faligned, aligned (0));         /* { dg-warning "requested alignment .0. is not a positive power of 2" } */`; `A (0, faligned_1, aligned (0));       /* { dg-warning "requested alignment .0. is not a positive power of 2" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `{ dg-options "-Wall -ftrack-macro-expansion=0" }`; `{ dg-options "-Wall -Wno-narrowing -Wno-unused-local-typedefs -ftrack-macro-expansion=0" { target c++ } }`; `{ dg-additional-options "-DSKIP_ALIAS" { target { { *-*-darwin* hppa*-*-hpux } || { ! alias } } } }`.
- Diagnostic expectations: `A (0, fnone, aligned (0));            /* { dg-warning "requested alignment .0. is not a positive power of 2" } */`; `A (0, faligned, aligned (0));         /* { dg-warning "requested alignment .0. is not a positive power of 2" } */`; `A (0, faligned_1, aligned (0));       /* { dg-warning "requested alignment .0. is not a positive power of 2" } */`; `A (0, faligned_2, aligned (0));       /* { dg-warning "requested alignment .0. is not a positive power of 2" } */`.
- Target gating: `{ dg-options "-Wall -Wno-narrowing -Wno-unused-local-typedefs -ftrack-macro-expansion=0" { target c++ } }`; `{ dg-additional-options "-DSKIP_ALIAS" { target { { *-*-darwin* hppa*-*-hpux } || { ! alias } } } }`.
