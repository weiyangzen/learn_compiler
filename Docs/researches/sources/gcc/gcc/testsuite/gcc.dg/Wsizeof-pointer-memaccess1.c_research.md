# Research: sources/gcc/gcc/testsuite/gcc.dg/Wsizeof-pointer-memaccess1.c

## Purpose
Test -Wsizeof-pointer-memaccess warnings. This GCC C testsuite file targets the `Wsizeof-pointer-memaccess1.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 3 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-Wall -Wno-array-bounds -Wno-sizeof-array-argument -Wno-stringop-overflow -Wno-stringop-overread" }`.

## Important APIs/Data Structures
- Functions: `int f1 (void *x, int z)`; `int f2 (void *x, int z)`; `int f3 (void *x, char *y, int z, X w)`.
- External declarations: `extern void bzero (void *, size_t);`; `extern void bcopy (void *, const void *, size_t);`; `extern int bcmp (const void *, const void *, size_t);`.
- Data structures: `struct A { short a, b; int c, d; long e, f; };`; `struct B {};`.
- Typedefs: `typedef __SIZE_TYPE__ size_t;`; `typedef struct A TA;`; `typedef struct A *PA;`; `typedef TA *PTA;`; `typedef struct B TB;`; `typedef struct B *PB;` ...
- Compiler builtins under test: `__builtin_alloca`.

## Control Flow
Top-level control flow is carried by `f1`, `f2`, `f3`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-Wall -Wno-array-bounds -Wno-sizeof-array-argument -Wno-stringop-overflow -Wno-stringop-overread" }`.
- The testcase depends on GCC builtin semantics, object-size inference, or optimization-time folding rather than linked library behavior.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Small optimizer changes can invalidate the scenario because the warning depends on constant folding, alias reasoning, or builtin expansion details.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-Wall -Wno-array-bounds -Wno-sizeof-array-argument -Wno-stringop-overflow -Wno-stringop-overread" }`.
- In-source diagnostic annotations: 119 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
