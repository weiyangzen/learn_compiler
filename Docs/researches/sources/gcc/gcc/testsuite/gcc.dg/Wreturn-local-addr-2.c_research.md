# Research: sources/gcc/gcc/testsuite/gcc.dg/Wreturn-local-addr-2.c

## Purpose
PR c/71924 - missing -Wreturn-local-addr returning alloca result This GCC C testsuite file targets the `Wreturn-local-addr-2.c` warning or diagnostic scenario. It is assertion-driven: expected compiler output is encoded with `dg-warning`, not with runtime checks. The translation unit exposes 30 top-level function definitions that create the warning trigger. Its behavior is gated by `{ dg-options "-O2 -Wall" }`.

## Important APIs/Data Structures
- Functions: `ATTR (noipa) void* return_alloca (int n)`; `ATTR (noipa) void* return_alloca_index_cst (int n)`; `ATTR (noipa) void* return_alloca_plus_cst (int n)`; `ATTR (noipa) void* return_alloca_plus_var (int n, int i)`; `ATTR (noipa) void* return_alloca_member_1 (int n)`; `ATTR (noipa) void* return_alloca_member_2 (int n)`; `ATTR (noipa) void* return_alloca_flexarray (int n)`; `ATTR (noipa) void* return_array (void)` ...
- External declarations: `void sink (void*, ...);`.
- Data structures: `struct A { int a, b, c; };`; `struct B { int a, b, c[]; };`.
- Key globals or file-scope declarations: `extern int global[32];`.
- Preprocessor surface: `#define ATTR(...) __attribute__ ((__VA_ARGS__))`.
- Compiler builtins under test: `__builtin_alloca`.
- GCC attributes are part of the test surface and influence inlining, nonnull contracts, or warning suppression paths where present.

## Control Flow
Top-level control flow is carried by `return_alloca`, `return_alloca_index_cst`, `return_alloca_plus_cst`, `return_alloca_plus_var`, `return_alloca_member_1`, `return_alloca_member_2`, `return_alloca_flexarray`, `return_array`, `return_array_index_cst`, `return_array_plus_cst`, `return_array_plus_var`, `return_array_member_1`, `return_array_member_2`, `return_vla`, `return_vla_index_cst`, `return_vla_plus_cst`, `return_vla_index_var`, `return_vla_plus_var`, `return_vla_member_1`, `return_vla_member_2`, `return_alloca_or_alloca`, `return_alloca_or_alloca_2`, `return_array_or_array`, `return_array_or_array_plus_var`, `may_return_global_or_alloca`, `may_return_global_or_alloca_plus_cst`, `may_return_global_or_array`, `may_return_global_or_array_plus_cst`, `may_return_global_or_vla`, `may_return_global_or_vla_plus_cst`. The decisive control points are the expressions annotated with DejaGnu expectations, since those are where GCC must emit or avoid diagnostics. Relevant source constructs include conditional operators.

## Dependencies
- Harness action: `{ dg-do compile }`.
- Compiler mode: `{ dg-options "-O2 -Wall" }`.
- The testcase depends on GCC builtin semantics, object-size inference, or optimization-time folding rather than linked library behavior.

## Integration Points
- Expected diagnostics are anchored directly in source comments next to the triggering expressions, so test pass/fail depends on wording and source location matching.
- It plugs into the `gcc.dg` regression suite as a compile-only or assemble-only unit whose success criterion is diagnostic behavior, not program output.

## Risks
- Small optimizer changes can invalidate the scenario because the warning depends on constant folding, alias reasoning, or builtin expansion details.
- Many expectations are concentrated in one file, so a single GCC change can create wide failure blast radius within this testcase.

## Test/Build Signals
- Primary action: `{ dg-do compile }`.
- Build flags: `{ dg-options "-O2 -Wall" }`.
- In-source diagnostic annotations: 30 total `dg-warning`/`dg-error`/`dg-message`/`dg-bogus`/`dg-prune-output` markers.
