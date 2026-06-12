# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-has-attribute-5.c

## Purpose
Verify __builtin_has_attribute return value for attributes constructor and destructor with explicit priorities. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is driven through builtins such as `__builtin_has_attribute`.

## Important APIs and Data Structures
- Functions under test: `test_ctor_dtor_prio`.
- Builtin entry points: `__builtin_has_attribute`.
- Attribute-related surface: `__attribute__`.

## Control Flow
Control flow is declaration-driven. Helper macros expand into compile-time queries, and the compiler front end is expected to accept or reject each query without needing a meaningful runtime path.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-Wall -ftrack-macro-expansion=0" }`; `{ dg-options "-Wall -Wno-narrowing -Wno-unused -ftrack-macro-expansion=0" { target c++ } }  */`.
- Target gating matters: `{ dg-do compile { target init_priority } }`; `{ dg-options "-Wall -Wno-narrowing -Wno-unused -ftrack-macro-expansion=0" { target c++ } }  */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/builtin-has-attribute-5.c`, so exact source spelling and line placement are part of the contract.

## Risks
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `{ dg-options "-Wall -ftrack-macro-expansion=0" }`; `{ dg-options "-Wall -Wno-narrowing -Wno-unused -ftrack-macro-expansion=0" { target c++ } }  */`.
- Target gating: `{ dg-do compile { target init_priority } }`; `{ dg-options "-Wall -Wno-narrowing -Wno-unused -ftrack-macro-expansion=0" { target c++ } }  */`.
