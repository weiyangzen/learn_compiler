# Research: sources/gcc/gcc/testsuite/gcc.dg/Wrestrict-23.c

## Purpose
PR tree-optimization/102238 - missing -Wrestrict on sprintf formatting a struct member into enclosing object This GCC C testsuite file targets the `Wrestrict-23.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, `dg-bogus`, not with runtime checks. The translation unit exposes 4 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall -Wno-format-overflow" }`.

## Important APIs/Data Structures
- Functions: `void test_warn_src_decl_plus (void)`; `void test_warn_src_ptr_plus (struct B *p)`; `void test_warn_dst_decl_plus (void)`; `void test_warn_dst_ptr_plus (struct B *p)`.
- External declarations: `extern int sprintf (char*, const char*, ...);`; `extern void sink (void*, ...);`.
- Data structures: `struct A { char a[4]; };`; `struct B { struct A a1, a2; };`; `enum { B_a2_a_off = __builtin_offsetof (struct B, a2.a) };`.
- Key globals or file-scope declarations: `extern struct B eb;`.
- Compiler builtins under test: `__builtin_offsetof`.

## Control Flow
Top-level control flow is carried by `test_warn_src_decl_plus`, `test_warn_src_ptr_plus`, `test_warn_dst_decl_plus`, `test_warn_dst_ptr_plus`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Most probes are straight-line expressions or initializers designed to isolate one warning path at a time.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall -Wno-format-overflow" }`.
- The testcase depends on GCC builtin semantics, object-size inference, or optimization-time folding rather than linked library behavior.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- The file also constrains secondary notes or suppresses unwanted companion output through `sprintf (d, "%s", s); // { dg-bogus "-Wrestrict" }`; `sprintf (d, "%s", s); // { dg-bogus "-Wrestrict" }`; `sprintf (d, "%s", s); // { dg-bogus "-Wrestrict" }`; `sprintf (d, "%s", s); // { dg-bogus "-Wrestrict" }`.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Small optimizer changes can invalidate the scenario because the warning depends on constant folding, alias reasoning, or builtin expansion details.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall -Wno-format-overflow" }`.
- In-source diagnostic annotations: 16 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
