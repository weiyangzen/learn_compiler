# Research: sources/gcc/gcc/testsuite/c-c++-common/attr-warn-unused-result.c

## Purpose
warn_unused_result attribute tests. The test is compile-only and encodes its verdict through diagnostics, dumps, or emitted assembly. The interesting compiler surface is attribute handling rather than ordinary program behavior.

## Important APIs and Data Structures
- Functions under test: `check3`, `check7`, `check8`, `check9`, `check_int_result`, `check11`, `test`.
- Attribute-related surface: `__attribute__`.
- Named types or declarations that carry the scenario: `typedef i`.
- File-scope state worth noticing: `fnt fnptr;`; `int k;`.

## Control Flow
The file has only lightweight executable structure. Compilation itself is the assertion, so the control-flow shape mainly exists to anchor warnings, errors, or optimizer dumps on stable source lines.

## Dependencies
- Compiler-mode dependencies come from DejaGnu options such as `/* { dg-options "-O -ftrack-macro-expansion=0" } */`.

## Integration Points
- Integrated into the GCC DejaGnu testsuite as `sources/gcc/gcc/testsuite/c-c++-common/attr-warn-unused-result.c`, so exact source spelling and line placement are part of the contract.
- Front-end integration is expressed through expected diagnostics attached to specific statements: `WUR void check2 (void); /* { dg-warning "attribute ignored" } */`; `check1 ();		/* { dg-warning "ignoring return value of" } */`; `(void) check1 ();	/* { dg-warning "ignoring return value of" } */`.

## Risks
- Diagnostic wording and source line stability are brittle; front-end message changes can break the test without changing semantics.

## Test and Build Signals
- Harness mode: `compile`.
- Build options/signals: `/* { dg-options "-O -ftrack-macro-expansion=0" } */`.
- Diagnostic expectations: `WUR void check2 (void); /* { dg-warning "attribute ignored" } */`; `check1 ();		/* { dg-warning "ignoring return value of" } */`; `(void) check1 ();	/* { dg-warning "ignoring return value of" } */`; `check1 (), bar ();	/* { dg-warning "ignoring return value of" } */`.
