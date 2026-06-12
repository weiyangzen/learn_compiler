# Research: sources/gcc/gcc/testsuite/gcc.dg/pragma-darwin-2.c

## Purpose
This compile-only testcase exercises GCC handling of mark pragmas and their side effects.

It is intentionally small so the testsuite can pin one parser, optimizer, or diagnostic regression without unrelated program structure obscuring the signal.

## Important APIs/Data Structures
- Defined functions: `foo`.
- There are no elaborate user-defined data structures; the testcase mostly moves through scalars, pointers, and direct expressions crafted to trigger one compiler behavior.
- The main GCC-facing API surface is pragmas `mark "last case" "hi"`, `mark 802.11x 1_2_3`, `mark •••• marker ••••`.

## Control Flow
- The translation unit exposes 1 function definition(s): `foo`.
- Control flow is centered on 3 conditional branch(es).
- Any defined functions are leaf probes that isolate one parser, optimizer, or diagnostic scenario at a time.

## Dependencies
- There are no external include dependencies; the testcase is mostly self-contained.
- GCC-specific dependencies include pragma handling via `mark`, `mark`, `mark`.
- Target coupling is explicit: `Darwin`.

## Integration Points
- It integrates as a compile-only regression: parsing, diagnostics, and optimization side effects are the intended observable outputs.
- Pragma state is an integration surface here: the testcase depends on GCC preserving, restoring, or rejecting pragma-driven state exactly as specified.

## Risks
- Pragma tests rely on exact parser state transitions and wording, so front-end refactors can cause false regressions.

## Test/Build Signals
- Harness directives captured from the file:
  - `/* { dg-do compile { target *-*-darwin* } } */`
