# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-16.c

## Purpose
PR tree-optimization/85753 - missing -Wrestrict on memcpy into a member array This GCC C testsuite file targets the `Wrestrict-16.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 6 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall -ftrack-macro-expansion=0" }`.

## Important APIs/Data Structures
- Functions: `void test_aggr_idx_nowarn (int i, int j)`; `void test_aggr_idx_warn (int i, int j)`; `void test_aggr_off_nowarn (int i, int j)`; `void test_aggr_off_warn (int i, int j)`; `void test_basic_32 (int i, int j)`; `void test_basic_64 (int i, int j)`.
- External declarations: `void sink (void*);`.
- Data structures: `struct { char a[16]; }`.
- Key globals or file-scope declarations: `char a[16];`; `x;`; `__UINT32_TYPE__ i32;`; `__UINT64_TYPE__ i64;`.
- Preprocessor surface: `#define memcpy   __builtin_memcpy`; `#define T(call) sink (call)`.
- Compiler builtins under test: `__builtin_memcpy`.

## Control Flow
Top-level control flow is carried by `test_aggr_idx_nowarn`, `test_aggr_idx_warn`, `test_aggr_off_nowarn`, `test_aggr_off_warn`, `test_basic_32`, `test_basic_64`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall -ftrack-macro-expansion=0" }`.
- The testcase depends on GCC builtin semantics, object-size inference, or optimization-time folding rather than linked library behavior.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Small optimizer changes can invalidate the scenario because the warning depends on constant folding, alias reasoning, or builtin expansion details.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall -ftrack-macro-expansion=0" }`.
- In-source diagnostic annotations: 12 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
