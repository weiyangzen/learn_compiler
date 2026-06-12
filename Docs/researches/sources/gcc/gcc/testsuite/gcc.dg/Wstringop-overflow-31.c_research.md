# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-31.c

## Purpose
PR middle-end/93646 - confusing -Wstringop-truncation on strncat where -Wstringop-overflow is expected It exercises string built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `strlen`, `strncat`, `f0`, `f1`, `g0`, `g1`
- Local test entry points: `f0`, `f1`, `g0`, `g1`

## Control Flow
- Each function is a minimal straight-line harness ending at the built-in or assignment that should warn, should not warn, or should emit notes.
- DejaGnu annotations encode the oracle inline, combining `warning`, `message` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `strlen`, `strncat`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall`.
- Also checks note emission, not just the primary warning, so callers can trace which concrete object or offset GCC selected.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall` in the file header.
- Diagnostic signal: 2 expected warnings, 0 guarded bogus-warning checks, and 2 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `f0`, `f1`, `g0`, `g1`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
