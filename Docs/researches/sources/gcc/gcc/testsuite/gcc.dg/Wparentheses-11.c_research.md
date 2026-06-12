# Research: sources/gcc/gcc/testsuite/gcc.dg/Wparentheses-11.c

## Purpose
PR 7543. Test operation of -Wparentheses.  Precedence warnings. !a | b and !a & b. This GCC C testsuite file targets the `Wparentheses-11.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-bogus`, not with runtime checks. The translation unit exposes 2 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-Wparentheses" }`.

## Important APIs/Data Structures
- Functions: `int bar (int a, int b, int c)`; `int baz (int a, int b, int c)`.
- External declarations: `int foo (int);`.

## Control Flow
Top-level control flow is carried by `bar`, `baz`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wparentheses" }`.
- External prototypes are scaffolding only; they exist to drive type and warning analysis during compilation.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `foo (b & !a); /* { dg-bogus "parentheses" "bogus warning" }`; `foo (2 & !a); /* { dg-bogus "parentheses" "correct warning" }`; `foo (2 & !1); /* { dg-bogus "parentheses" "correct warning" }`; `foo (b | !a); /* { dg-bogus "parentheses" "correct warning" }`; `foo (2 | !a); /* { dg-bogus "parentheses" "correct warning" }` ...
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wparentheses" }`.
- In-source diagnostic annotations: 61 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
