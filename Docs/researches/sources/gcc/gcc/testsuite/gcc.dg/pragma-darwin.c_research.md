# Research: sources/gcc/gcc/testsuite/gcc.dg/pragma-darwin.c

## Purpose
This runtime testcase exercises GCC handling of mark, options, segment pragmas and their side effects.

It keeps runtime logic minimal and turns semantic mismatches into an immediate failing exit, making optimizer or code-generation regressions visible to the harness.

## Important APIs/Data Structures
- Defined functions: `main`, `unused_err_test`.
- Important data/type carriers are aggregate tags `struct s1`, `struct s2`, `struct s3`, `struct s4`.
- The main GCC-facing API surface is pragmas `mark hey hey ho`, `options 23`, `options align`, `options align natural`, `options align=45`, `options align=foo`, ... (10 more).

## Control Flow
- The translation unit exposes 2 function definition(s): `main`, `unused_err_test`.
- Control flow is centered on 4 conditional branch(es).
- Runtime validation is fail-fast: any semantic mismatch terminates via `abort` or `__builtin_abort`.

## Dependencies
- There are no external include dependencies; the testcase is mostly self-contained.
- GCC-specific dependencies include pragma handling via `mark`, `options`, `options`, `options`, `options`, `options`, ... (10 more).
- Target coupling is explicit: `Darwin`.

## Integration Points
- It integrates with the GCC testsuite as a runtime regression: the harness must compile, execute, and observe a clean exit status.
- Embedded DejaGnu annotations make exact warning/error behavior part of the file’s external contract.
- Pragma state is an integration surface here: the testcase depends on GCC preserving, restoring, or rejecting pragma-driven state exactly as specified.

## Risks
- Pragma tests rely on exact parser state transitions and wording, so front-end refactors can cause false regressions.
- Runtime variants fail by aborting immediately, which minimizes noise but also limits post-failure diagnostic detail.

## Test/Build Signals
- Harness directives captured from the file:
  - `/* { dg-do run { target *-*-darwin* } } */`
  - `/* { dg-options "-O -Wunused" } */`
  - `#pragma options 23  /* { dg-warning "malformed '#pragma options'" } */`
  - `#pragma options align  /* { dg-warning "malformed '#pragma options'" } */`
  - `#pragma options align natural /* { dg-warning "malformed '#pragma options'" } */`
  - `#pragma options align=45 /* { dg-warning "malformed '#pragma options'" } */`
  - `#pragma options align=foo /* { dg-warning "malformed '#pragma options align" } */`
  - `#pragma options align=natural foo /* { dg-warning "junk at end of '#pragma options'" } */`
  - `/* { dg-warning "malformed '#pragma options align={mac68k|power|reset}', ignoring" "ignoring" { target *-*-* } .-1 } */`
  - `int x, z;  /* { dg-warning "unused variable 'z'" } */`
  - `#pragma unused  /* { dg-warning "missing '.' after '#pragma unused" } */`
  - `#pragma unused (a  /* { dg-warning "missing '.' after '#pragma unused" } */`
  - `#pragma unused (b) foo /* { dg-warning "junk at end of '#pragma unused'" } */`
