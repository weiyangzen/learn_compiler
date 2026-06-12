# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-13.c

## Purpose
PR tree-optimization/83519 - missing -Wrestrict on an overlapping strcpy to a non-member array This GCC C testsuite file targets the `Wrestrict-13.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 3 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall -Wrestrict" }`.

## Important APIs/Data Structures
- Functions: `void f (struct S *p, const char *s)`; `void g (const char *s)`; `void h (const char *s)`.
- External declarations: `extern char* stpcpy (char*, const char*);`.
- Data structures: `struct S { char a[17]; };`.
- Key globals or file-scope declarations: `char a[17];`.
- Compiler builtins under test: `__builtin_strcpy`.

## Control Flow
Top-level control flow is carried by `f`, `g`, `h`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall -Wrestrict" }`.
- The testcase depends on GCC builtin semantics, object-size inference, or optimization-time folding rather than linked library behavior.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Small optimizer changes can invalidate the scenario because the warning depends on constant folding, alias reasoning, or builtin expansion details.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall -Wrestrict" }`.
- In-source diagnostic annotations: 3 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
