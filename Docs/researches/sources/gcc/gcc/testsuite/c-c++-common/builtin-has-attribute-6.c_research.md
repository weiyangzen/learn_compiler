# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-has-attribute-6.c

## Purpose
PR c/88383 - ICE calling _builtin_has_attribute(r, aligned(N))) on an overaligned reference r PR c/89288 - ICE in tree_code_size, at tree.c:865. The interesting compiler surface is driven through builtins such as `__builtin_has_attribute`.

## Important APIs and Data Structures
- Functions under test: `test`.
- Builtin entry points: `__builtin_has_attribute`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `typedef Int8`.
- File-scope state worth noticing: `Int8 i8ref;`.

## Control Flow
Control flow is declaration-driven. Helper macros expand into compile-time queries, and the compiler front end is expected to accept or reject each query without needing a meaningful runtime path.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-Wall -ftrack-macro-expansion=0" }`; `{ dg-options "-Wall -Wno-narrowing -Wno-unused -ftrack-macro-expansion=0" { target c++ } }  */`.
- Target gating matters: `{ dg-options "-Wall -Wno-narrowing -Wno-unused -ftrack-macro-expansion=0" { target c++ } }  */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/builtin-has-attribute-6.c`, so exact source spelling and line placement are part of the contract.

## Risks
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode is not explicitly declared in the file-level directives.
- Build options/signals: `{ dg-options "-Wall -ftrack-macro-expansion=0" }`; `{ dg-options "-Wall -Wno-narrowing -Wno-unused -ftrack-macro-expansion=0" { target c++ } }  */`.
- Target gating: `{ dg-options "-Wall -Wno-narrowing -Wno-unused -ftrack-macro-expansion=0" { target c++ } }  */`.
