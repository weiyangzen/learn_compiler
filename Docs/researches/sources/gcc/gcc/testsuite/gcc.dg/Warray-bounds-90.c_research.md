# Research: sources/gcc/gcc/testsuite/gcc.dg/Warray-bounds-90.c

## Purpose
- This file is a GCC testsuite regression case in `gcc.dg`.
- PR middle-end/102453 - buffer overflow by atomic built-ins not diagnosed Verify that out-of-bounds accesses by atomic functions are diagnosed.

## Important APIs/Data Structures
- Functions under test: nowarn_atomic_load, warn_atomic_load_note, warn_atomic_load, warn_atomic_store.
- Macros driving the scenario: load, store, add_fetch, sub_fetch, and_fetch, or_fetch, xor_fetch, nand_fetch, sink.
- The real externally observed API is the expected diagnostic stream encoded by `dg-warning`, `dg-bogus`, `dg-message`, or `dg-error` annotations.

## Control Flow
- The test is organized as 4 small functions that each encode a single optimizer-visible pointer or array-bounds scenario.
- The important branch outcome is the diagnostic expectation matrix encoded in the source comments (warning=27; message=1).
- Where loops or guards appear, they exist to shape SSA ranges, object sizes, or inlining context so the warning pass sees a specific proven bound instead of a fully unknown one.

## Dependencies
- Extern declarations supply library or test-harness entry points without needing definitions here: _Bool eb; char ec; short int esi; int ei; long int eli; long long int elli; ... .
- The file also depends on DejaGnu `dg-*` directives, which are the contract between the source and the GCC testsuite runner.

## Integration Points
- This source integrates with GCC warning passes that use object-size, range propagation, builtin folding, and inlining context to derive subobject bounds.

## Risks
- The result is optimization-sensitive: most scenarios rely on constant folding, VRP or ranger, or builtin expansion at the configured optimization level.
- Diagnostics are checked partly by wording and location, so macro-expansion tracking is disabled in some cases to keep messages stable.

## Test/Build Signals
- Build mode: compile-only DejaGnu test (`dg-do compile`).
- Primary compiler options: -O2 -Wall -ftrack-macro-expansion=0.
- Diagnostic expectations present: warning=27, message=1.
