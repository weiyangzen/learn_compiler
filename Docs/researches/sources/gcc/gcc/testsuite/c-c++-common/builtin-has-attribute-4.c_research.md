# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-has-attribute-4.c

## Purpose
Verify __builtin_has_attribute return value for variables. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is driven through builtins such as `__builtin_has_attribute`.

## Important APIs and Data Structures
- Functions under test: `test_aligned`, `test_alias`, `test_cleanup`, `test_common`, `test_externally_visible`, `test_mode`, `test_nonstring`, `test_packed`.
- Builtin entry points: `__builtin_has_attribute`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `struct PackedMember`, `typedef vnone`.
- File-scope state worth noticing: `int vnone;`; `int vtarget;`; `} gpak[2];`; `int var_init_strong = 123;`.

## Control Flow
Control flow is declaration-driven. Helper macros expand into compile-time queries, and the compiler front end is expected to accept or reject each query without needing a meaningful runtime path.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-Wall -ftrack-macro-expansion=0" }`; `{ dg-options "-Wall -Wno-narrowing -Wno-unused -ftrack-macro-expansion=0" { target c++ } }`; `{ dg-additional-options "-DSKIP_ALIAS" { target *-*-darwin* } }`.
- Target gating matters: `{ dg-skip-if "No section attribute" { { hppa*-*-hpux* } && { ! lp64 } } }`; `{ dg-options "-Wall -Wno-narrowing -Wno-unused -ftrack-macro-expansion=0" { target c++ } }`; `{ dg-additional-options "-DSKIP_ALIAS" { target *-*-darwin* } }`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/builtin-has-attribute-4.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `A (0, vnone, aligned (0));      /* { dg-warning "requested alignment .0. is not a positive power of 2" } */`; `A (0, valigned, aligned (0));   /* { dg-warning "requested alignment .0. is not a positive power of 2" } */`; `A (0, valigned_1, aligned (0)); /* { dg-warning "requested alignment .0. is not a positive power of 2" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `{ dg-options "-Wall -ftrack-macro-expansion=0" }`; `{ dg-options "-Wall -Wno-narrowing -Wno-unused -ftrack-macro-expansion=0" { target c++ } }`; `{ dg-additional-options "-DSKIP_ALIAS" { target *-*-darwin* } }`.
- Diagnostic expectations: `A (0, vnone, aligned (0));      /* { dg-warning "requested alignment .0. is not a positive power of 2" } */`; `A (0, valigned, aligned (0));   /* { dg-warning "requested alignment .0. is not a positive power of 2" } */`; `A (0, valigned_1, aligned (0)); /* { dg-warning "requested alignment .0. is not a positive power of 2" } */`; `A (0, valigned_2, aligned (0)); /* { dg-warning "requested alignment .0. is not a positive power of 2" } */`.
- Target gating: `{ dg-skip-if "No section attribute" { { hppa*-*-hpux* } && { ! lp64 } } }`; `{ dg-options "-Wall -Wno-narrowing -Wno-unused -ftrack-macro-expansion=0" { target c++ } }`; `{ dg-additional-options "-DSKIP_ALIAS" { target *-*-darwin* } }`; `{ dg-require-visibility "hidden" }`.
