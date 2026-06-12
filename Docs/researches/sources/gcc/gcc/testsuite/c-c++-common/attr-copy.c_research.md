# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-copy.c

## Purpose
PR c++/94346 - ICE due to handle_copy_attribute. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is driven through builtins such as `__builtin_offsetof`.

## Important APIs and Data Structures
- There is no substantial runtime API surface; the file mostly uses declarations or expressions to trigger compiler behavior.
- Builtin entry points: `__builtin_offsetof`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `struct ATTR`, `struct C`, `struct A`.
- File-scope state worth noticing: `};`.

## Control Flow
No meaningful runtime control flow is required. The declarations at file scope are enough to drive parsing and semantic checks.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-Wall" } */`.
- Target gating matters: `/* { dg-warning "attribute ignored" "" { target default_packed } .-1 } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-copy.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `/* { dg-warning "attribute ignored" "" { target default_packed } .-1 } */`; `ATTR (copy ((bar (), alloc1))) void alloc3 (int);  /* { dg-warning "'alloc_size' attribute ignored on a function returning 'void'" } */`; `ATTR (copy ((bar (), (F*)0))) void alloc5 (int, int);  /* { dg-warning "'alloc_size' attribute ignored on a function returning 'void'" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `{ dg-options "-Wall" } */`.
- Diagnostic expectations: `/* { dg-warning "attribute ignored" "" { target default_packed } .-1 } */`; `ATTR (copy ((bar (), alloc1))) void alloc3 (int);  /* { dg-warning "'alloc_size' attribute ignored on a function returning 'void'" } */`; `ATTR (copy ((bar (), (F*)0))) void alloc5 (int, int);  /* { dg-warning "'alloc_size' attribute ignored on a function returning 'void'" } */`.
- Target gating: `/* { dg-warning "attribute ignored" "" { target default_packed } .-1 } */`.
