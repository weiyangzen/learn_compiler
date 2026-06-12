# Research: sources/gcc/gcc/testsuite/gcc.dg/pragma-align-2.c

## Purpose
This runtime testcase exercises GCC handling of align pragmas and their side effects.

It keeps runtime logic minimal and turns semantic mismatches into an immediate failing exit, making optimizer or code-generation regressions visible to the harness.

## Important APIs/Data Structures
- Defined functions: `main`.
- Important data/type carriers are macros `MACRO`, `MACRO2`.
- The main GCC-facing API surface is pragmas `align 1(x1)`, `align 2(x2)`, `align 4(x4)`, `align 8(x8,y8,z8)`, `align 16(x16)`, `align 32(x32)`, ... (11 more).

## Control Flow
- The translation unit exposes 1 function definition(s): `main`.
- Control flow is centered on 10 conditional branch(es).
- Runtime validation is fail-fast: any semantic mismatch terminates via `abort` or `__builtin_abort`.

## Dependencies
- There are no external include dependencies; the testcase is mostly self-contained.
- GCC-specific dependencies include pragma handling via `align`, `align`, `align`, `align`, `align`, `align`, ... (11 more).
- No strong architecture dependency is encoded in the source body; any portability limits come from the harness directives.

## Integration Points
- It integrates with the GCC testsuite as a runtime regression: the harness must compile, execute, and observe a clean exit status.
- Embedded DejaGnu annotations make exact warning/error behavior part of the file’s external contract.
- Pragma state is an integration surface here: the testcase depends on GCC preserving, restoring, or rejecting pragma-driven state exactly as specified.

## Risks
- Pragma tests rely on exact parser state transitions and wording, so front-end refactors can cause false regressions.
- Runtime variants fail by aborting immediately, which minimizes noise but also limits post-failure diagnostic detail.

## Test/Build Signals
- Harness directives captured from the file:
  - `/* { dg-do run { target *-*-solaris2.* } } */`
  - `/* { dg-options "-std=gnu99" } */`
  - `#pragma align 9(odd_align)	/* { dg-warning "invalid alignment" } */`
  - `#pragma align 256(high_align)	/* { dg-warning "invalid alignment" } */`
  - `#pragma align -1(neg_align)	/* { dg-warning "malformed" } */`
  - `#pragma align bad_align		/* { dg-warning "malformed" } */`
  - `#pragma align 1(bad_align	/* { dg-warning "malformed" } */`
  - `#pragma align 16(x)		/* { dg-warning "must appear before" } */`
