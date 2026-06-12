# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-1.c

## Purpose
Test to exercise attribute "nonstring" syntax. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- Functions under test: `func`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `struct S`, `struct NONSTR`, `typedef nschar_t`.
- File-scope state worth noticing: `};`.

## Control Flow
The file has only lightweight executable structure. Compilation itself is the assertion, so the control-flow shape mainly exists to anchor warnings, errors, or optimizer dumps on stable source lines.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `{ dg-options "-Wattributes" }  */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-nonstring-1.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `extern NONSTR char c1;         /* { dg-warning ".nonstring. attribute ignored on objects of type .char." } */`; `extern NONSTR int i1;         /* { dg-warning ".nonstring. attribute ignored on objects of type .int." } */`; `extern NONSTR int ia1[];      /* { dg-warning ".nonstring. attribute ignored on objects of type .int *\\\[\\\]." } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `{ dg-options "-Wattributes" }  */`.
- Diagnostic expectations: `extern NONSTR char c1;         /* { dg-warning ".nonstring. attribute ignored on objects of type .char." } */`; `extern NONSTR int i1;         /* { dg-warning ".nonstring. attribute ignored on objects of type .int." } */`; `extern NONSTR int ia1[];      /* { dg-warning ".nonstring. attribute ignored on objects of type .int *\\\[\\\]." } */`; `extern NONSTR int* pi1;       /* { dg-warning ".nonstring. attribute ignored on objects of type .int *\\*." } */`.
