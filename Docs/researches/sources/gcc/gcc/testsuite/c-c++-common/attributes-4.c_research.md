# Research: sources/gcc/gcc/testsuite/c-c++-common/attributes-4.c

## Purpose
PR c/88363 - alloc_align attribute doesn't accept enumerated arguments Verify that attribute positional arguments can refer to all C integer types except _Bool in both C and C++. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- There is no substantial runtime API surface; the file mostly uses declarations or expressions to trigger compiler behavior.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `enum A`, `enum might`, `typedef char16_t`, `typedef char32_t`, `typedef wchar_t`, `typedef i`.
- File-scope state worth noticing: `enum A { A0 };`.

## Control Flow
No meaningful runtime control flow is required. The declarations at file scope are enough to drive parsing and semantic checks.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-Wall" }`; `{ dg-options "-Wall -Wno-c++-compat" { target c } } */`.
- Target gating matters: `{ dg-options "-Wall -Wno-c++-compat" { target c } } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attributes-4.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `ATTR (alloc_align (1)) void* falloc_align_bool (bool);      /* { dg-warning "attribute argument value .1. refers to parameter type .\(_Bool|bool\)" } */`; `ATTR (alloc_align (1)) void* falloc_align_float (float);    /* { dg-warning "attribute argument value .1. refers to parameter type .float" } */`; `ATTR (alloc_align (1)) void* falloc_align_voidp (void*);    /* { dg-warning "attribute argument value .1. refers to parameter type .void ?\\\*" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `{ dg-options "-Wall" }`; `{ dg-options "-Wall -Wno-c++-compat" { target c } } */`.
- Diagnostic expectations: `ATTR (alloc_align (1)) void* falloc_align_bool (bool);      /* { dg-warning "attribute argument value .1. refers to parameter type .\(_Bool|bool\)" } */`; `ATTR (alloc_align (1)) void* falloc_align_float (float);    /* { dg-warning "attribute argument value .1. refers to parameter type .float" } */`; `ATTR (alloc_align (1)) void* falloc_align_voidp (void*);    /* { dg-warning "attribute argument value .1. refers to parameter type .void ?\\\*" } */`; `ATTR (alloc_align (1)) void* falloc_align_struct (S);       /* { dg-warning "attribute argument value .1. refers to parameter type .S" } */`.
- Target gating: `{ dg-options "-Wall -Wno-c++-compat" { target c } } */`.
