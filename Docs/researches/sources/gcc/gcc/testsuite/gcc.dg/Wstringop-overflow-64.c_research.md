# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-64.c

## Purpose
PR middle-end/92936 - missing warning on a past-the-end store to a PHI It exercises allocated object size tracking, raw memory built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `malloc`, `memset`, `f2`, `f3`, `f3_2`, `f3_3`, `f4`, `f9`
- Local test entry points: `f2`, `f3`, `f3_2`, `f3_3`, `f4`, `f9`

## Control Flow
- Each function is a minimal straight-line harness ending at the built-in or assignment that should warn, should not warn, or should emit notes.
- DejaGnu annotations encode the oracle inline, combining `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `malloc`, `memset`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall -Wno-array-bounds`.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall -Wno-array-bounds` in the file header.
- Diagnostic signal: 6 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `f2`, `f3`, `f3_2`, `f3_3`, `f4`, `f9`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
