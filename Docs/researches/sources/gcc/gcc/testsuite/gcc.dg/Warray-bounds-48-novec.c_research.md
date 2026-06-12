# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-48-novec.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR middle-end/91647 - missing -Warray-bounds accessing a zero-length array of a declared object
- The focus is zero-length or flexible trailing members in concrete objects, including how much tail padding GCC is allowed to treat as reachable before warning.

## Important APIs/Data Structures
- Functions under test: warn_ax_local, nowarn_ax_extern, warn_ax_local_buf, warn_ax_extern_buf, nowarn_ax_extern_bufx, nowarn_ax_ref, test_ax, warn_a0_local, warn_a0_extern, warn_a0_local_buf, warn_a0_extern_buf, nowarn_a0_extern_bufx, ... .
- Data structures: struct AX, struct definition, struct A0, struct A1, struct A2.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 26 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (warning=33; message=7).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.

## Dependencies
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.
- Vectorization is explicitly disabled so the test pins behavior to scalar analysis and avoids vectorizer-dependent warning differences.

## Risks
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.
- Analyzer precision may differ when vectorization is enabled, which is why some variants pin `-fno-tree-vectorize`.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall -fno-tree-vectorize.
- Diagnostic expectations present: warning=33, message=7.
