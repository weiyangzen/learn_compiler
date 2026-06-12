# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-71.c

## Purpose
PR tree-optimization/97027 - missing warning on buffer overflow storing a larger scalar into a smaller array Verify warnings for overflow by stores of results of built-in functions. It exercises allocated object size tracking, string built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `abs`, `alloca`, `nan`, `nand32`, `strlen`, `strcpy`, `nowarn_abs`, `warn_abs`, `nowarn_alloca`, `warn_alloca`, `nowarn_complex`, `complex`
- Local test entry points: `nowarn_abs`, `warn_abs`, `nowarn_alloca`, `warn_alloca`, `nowarn_complex`, `warn_complex`, `__attribute__`, `nowarn_strlen`, `warn_strlen`, `nowarn_strcpy`, `warn_strcpy`
- Attributes/macros steering analysis: `noipa`

## Control Flow
- Each function is a minimal straight-line harness ending at the built-in or assignment that should warn, should not warn, or should emit notes.
- DejaGnu annotations encode the oracle inline, combining `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `abs`, `alloca`, `nan`, `strlen`, `strcpy`, because warning logic is attached to those calls or their inferred object sizes.
- Attribute metadata is part of the dependency surface because GCC front-end annotations feed later object-size diagnostics.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2`.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.
- Existing `xfail` markers show known instability or target sensitivity, so behavior may legitimately differ until the underlying analyzer limitation is fixed.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2` in the file header.
- Diagnostic signal: 9 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `nowarn_abs`, `warn_abs`, `nowarn_alloca`, `warn_alloca`, `nowarn_complex`, `warn_complex`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
