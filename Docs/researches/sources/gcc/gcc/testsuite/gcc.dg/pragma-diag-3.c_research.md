# Research: sources/gcc/gcc/testsuite/gcc.dg/pragma-diag-3.c

## Purpose
This compile-only GCC regression testcase is anchored to PR c/66098 - #pragma diagnostic 'ignored' not fully undone by pop for strict-overflow.

It is intentionally small so the testsuite can pin one parser, optimizer, or diagnostic regression without unrelated program structure obscuring the signal.

## Important APIs/Data Structures
- Defined functions: `testing2`, `testing3`, `bar`, `f`.
- Important data/type carriers are aggregate tags `enum EE`.
- The main GCC-facing API surface is pragmas `GCC diagnostic push`, `GCC diagnostic ignored "-Wstrict-overflow"`, `GCC diagnostic pop`, `GCC diagnostic push`, `GCC diagnostic ignored "-Wsign-compare"`, `GCC diagnostic pop`, ... (3 more).

## Control Flow
- The translation unit exposes 4 function definition(s): `testing2`, `testing3`, `bar`, `f`.
- Control flow is centered on 2 switch(es), 3 ternary expression(s).
- Any defined functions are leaf probes that isolate one parser, optimizer, or diagnostic scenario at a time.

## Dependencies
- There are no external include dependencies; the testcase is mostly self-contained.
- GCC-specific dependencies include pragma handling via `GCC`, `GCC`, `GCC`, `GCC`, `GCC`, `GCC`, ... (3 more).
- No strong architecture dependency is encoded in the source body; any portability limits come from the harness directives.

## Integration Points
- It integrates as a compile-only regression: parsing, diagnostics, and optimization side effects are the intended observable outputs.
- Embedded DejaGnu annotations make exact warning/error behavior part of the file’s external contract.
- Pragma state is an integration surface here: the testcase depends on GCC preserving, restoring, or rejecting pragma-driven state exactly as specified.

## Risks
- Pragma tests rely on exact parser state transitions and wording, so front-end refactors can cause false regressions.

## Test/Build Signals
- Harness directives captured from the file:
  - `/* { dg-do compile } */`
  - `/* { dg-options "-Wswitch-enum -Wsign-compare -fstrict-overflow -Wstrict-overflow -Werror -Wno-error=switch-enum" } */`
  - `/* { dg-message "warnings being treated as errors" "" {target "*-*-*"} 0 } */`
  - `k + 4 < k; /* { dg-error "overflow" "" { xfail *-*-* } } */`
  - `x += x < y ? 1 : 0; /* { dg-error "comparison" } */`
  - `x += x < y ? 1 : 0; /* { dg-error "comparison" } */`
  - `switch (e) /* { dg-warning "switch" } */`
