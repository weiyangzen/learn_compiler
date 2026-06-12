# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-21.c

## Purpose
This GCC C testsuite file targets the `Wrestrict-21.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-bogus`, not with runtime checks. The translation unit exposes 2 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wrestrict" }`.

## Important APIs/Data Structures
- Functions: `static char * str_numth(char *dest, char *num, int type)`; `void DCH_to_char(char *in, char *out, int collid)`.
- Compiler builtins under test: `__builtin_strcat`, `__builtin_strcpy`.

## Control Flow
Top-level control flow is carried by `str_numth`, `DCH_to_char`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include if/else conditionals.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wrestrict" }`.
- The testcase depends on GCC builtin semantics, object-size inference, or optimization-time folding rather than linked library behavior.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `__builtin_strcpy(dest, num); /* { dg-bogus "is the same" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Small optimizer changes can invalidate the scenario because the warning depends on constant folding, alias reasoning, or builtin expansion details.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wrestrict" }`.
- In-source diagnostic annotations: 1 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
