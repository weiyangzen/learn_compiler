# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-warn-unused-result-2.c

## Purpose
PR c/82134. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- Functions under test: `test`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `struct S`.
- File-scope state worth noticing: `struct S {};`.

## Control Flow
The file has only lightweight executable structure. Compilation itself is the assertion, so the control-flow shape mainly exists to anchor warnings, errors, or optimizer dumps on stable source lines.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-additional-options -Wno-c++-compat { target c } } */`.
- Target gating matters: `/* { dg-additional-options -Wno-c++-compat { target c } } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-warn-unused-result-2.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `struct S s = foo(); /* { dg-bogus "ignoring return value of" } */`; `use_s(foo()); /* { dg-bogus "ignoring return value of" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.
- Target-specific skips or requirements show that behavior is architecture- or runtime-dependent and may not generalize across all configurations.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-additional-options -Wno-c++-compat { target c } } */`.
- Diagnostic expectations: `struct S s = foo(); /* { dg-bogus "ignoring return value of" } */`; `use_s(foo()); /* { dg-bogus "ignoring return value of" } */`.
- Target gating: `/* { dg-additional-options -Wno-c++-compat { target c } } */`.
