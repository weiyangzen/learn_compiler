# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-59.c

## Purpose
PR middle-end/92936 - missing warning on a past-the-end store to a PHI Exercise warnings for writing into one of two or more allocated objects. It exercises allocated object size tracking, raw memory built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `malloc`, `memset`, `sink`, `CHOOSE_MALLOC_2`, `CHOOSE_MALLOC_3`, `memset_malloc_2`, `memset_malloc_3`, `memset_malloc_2_same_size`, `memset_malloc_2_off`, `SR`
- Local test entry points: `memset_malloc_2`, `memset_malloc_3`, `memset_malloc_2_same_size`, `memset_malloc_2_off`
- Important macros: `INT_MAX`, `CHOOSE_MALLOC_2`, `CHOOSE_MALLOC_3`
- Local helper includes: `range.h`

## Control Flow
- Conditional branches gate the interesting call sites so the warning depends on range propagation or PHI/value selection instead of a single literal path.
- `sink`/escape calls keep intermediates live so the optimizer cannot trivially fold away the object or store sequence under test.
- DejaGnu annotations encode the oracle inline, combining `warning`, `message` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Uses local testsuite helpers: `range.h`.
- Relies on GCC built-ins/libc-shaped declarations for `malloc`, `memset`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall -Wno-array-bounds -ftrack-macro-expansion=0`.
- Also checks note emission, not just the primary warning, so callers can trace which concrete object or offset GCC selected.
- Exercises front-end `access` attributes feeding middle-end diagnostics for user-defined functions, which connects declaration metadata to warning emission.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.
- Existing `xfail` markers show known instability or target sensitivity, so behavior may legitimately differ until the underlying analyzer limitation is fixed.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall -Wno-array-bounds -ftrack-macro-expansion=0` in the file header.
- Diagnostic signal: 21 expected warnings, 0 guarded bogus-warning checks, and 15 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `memset_malloc_2`, `memset_malloc_3`, `memset_malloc_2_same_size`, `memset_malloc_2_off`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
