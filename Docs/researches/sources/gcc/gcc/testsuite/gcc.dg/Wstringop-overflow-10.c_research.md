# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-10.c

## Purpose
PR tree-optimization/89500 - ICE: tree check: expected integer_cst, have ssa_name in get_len This GCC C testsuite file targets the `Wstringop-overflow-10.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-bogus`, not with runtime checks. The translation unit exposes 4 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wstringop-overflow -Wstringop-truncation" }`.

## Important APIs/Data Structures
- Functions: `void foo (char *a)`; `void bar (char *a)`; `void baz (char *a)`; `void qux (char *a)`.
- External declarations: `void fill (char *);`.
- Compiler builtins under test: `__builtin_memcpy`, `__builtin_strlen`, `__builtin_strncpy`, `__builtin_strnlen`.

## Control Flow
Top-level control flow is carried by `foo`, `bar`, `baz`, `qux`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wstringop-overflow -Wstringop-truncation" }`.
- The testcase depends on GCC builtin semantics, object-size inference, or optimization-time folding rather than linked library behavior.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `__builtin_strncpy (a, b, __builtin_strnlen (b, 8)); /* { dg-bogus "specified bound depends on the length of the source argument" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Small optimizer changes can invalidate the scenario because the warning depends on constant folding, alias reasoning, or builtin expansion details.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wstringop-overflow -Wstringop-truncation" }`.
- In-source diagnostic annotations: 4 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
