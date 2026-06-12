# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-cdtor-1.c

## Purpose
PR c/90658. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- There is no substantial runtime API surface; the file mostly uses declarations or expressions to trigger compiler behavior.
- Attribute-related surface: `__attribute__`.

## Control Flow
No meaningful runtime control flow is required. The declarations at file scope are enough to drive parsing and semantic checks.

## Dependencies
- Target gating matters: `/* { dg-do compile { target init_priority } } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-cdtor-1.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `void g1 () __attribute__ ((constructor(f))); /* { dg-error "priorities must be integers" } */`; `void g2 () __attribute__ ((destructor(f))); /* { dg-error "priorities must be integers" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `compile`.
- Diagnostic expectations: `void g1 () __attribute__ ((constructor(f))); /* { dg-error "priorities must be integers" } */`; `void g2 () __attribute__ ((destructor(f))); /* { dg-error "priorities must be integers" } */`.
- Target gating: `/* { dg-do compile { target init_priority } } */`.
