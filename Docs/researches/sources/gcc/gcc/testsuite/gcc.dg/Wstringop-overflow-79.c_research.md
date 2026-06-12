# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-79.c

## Purpose
Verify that a separate note is issued for each offset into the same object after a -Wstringop-overflow.  Since all arguments are known the test doesn't need optimization.  Wstringop-overflow-79.c verifies they're also issued at -O2. It exercises raw memory built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `test_2_notes`, `memset`, `test_3_notes`, `test_4_notes`, `test_5_notes`
- Local test entry points: `test_2_notes`, `test_3_notes`, `test_4_notes`, `test_5_notes`

## Control Flow
- Conditional branches gate the interesting call sites so the warning depends on range propagation or PHI/value selection instead of a single literal path.
- A `switch` builds distinct pointer offsets to verify that GCC reports each feasible destination separately.
- DejaGnu annotations encode the oracle inline, combining `message`, `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `memset`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O0 -Wno-array-bounds`.
- Also checks note emission, not just the primary warning, so callers can trace which concrete object or offset GCC selected.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O0 -Wno-array-bounds` in the file header.
- Diagnostic signal: 4 expected warnings, 0 guarded bogus-warning checks, and 14 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `test_2_notes`, `test_3_notes`, `test_4_notes`, `test_5_notes`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
