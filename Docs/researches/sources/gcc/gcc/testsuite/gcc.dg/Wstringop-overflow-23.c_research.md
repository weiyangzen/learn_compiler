# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-23.c

## Purpose
PR middle-end/83859 - attribute to establish relation between parameters for buffer and its size Test to verify that with optimization enabled, -Wstringop-overflow warnings are issued for calls to user-defined functions with attribute access and with non-constant out-of-bounds arguments. It exercises `access` attribute contracts within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `INT_MIN`, `RDONLY`, `__attribute__`, `access`, `WRONLY`, `RDWR`, `rd2_1`, `test_rd2_1`, `sacrificing`, `SR`, `wr3_1`, `test_wr3_1`
- Local test entry points: `test_rd2_1`, `test_wr3_1`, `test_wrd2_1`, `test_wr1_2_inc`, `test_rd1_3_wr2_4`, `test_pfrd1`, `test_pfwr4_3`
- Key aggregate types: `struct Incomplete`
- Attributes/macros steering analysis: `access (read_only, __VA_ARGS__`, `access (write_only, __VA_ARGS__`, `access (read_write, __VA_ARGS__`
- Important macros: `INT_MAX`, `INT_MIN`, `RDONLY`, `WRONLY`, `RDWR`

## Control Flow
- Each function is a minimal straight-line harness ending at the built-in or assignment that should warn, should not warn, or should emit notes.
- DejaGnu annotations encode the oracle inline, combining `message`, `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Uses local testsuite helpers: `range.h`.
- Attribute metadata is part of the dependency surface because GCC front-end annotations feed later object-size diagnostics.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall`.
- Also checks note emission, not just the primary warning, so callers can trace which concrete object or offset GCC selected.
- Exercises front-end `access` attributes feeding middle-end diagnostics for user-defined functions, which connects declaration metadata to warning emission.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.
- Existing `xfail` markers show known instability or target sensitivity, so behavior may legitimately differ until the underlying analyzer limitation is fixed.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall` in the file header.
- Diagnostic signal: 16 expected warnings, 0 guarded bogus-warning checks, and 2 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `test_rd2_1`, `test_wr3_1`, `test_wrd2_1`, `test_wr1_2_inc`, `test_rd1_3_wr2_4`, `test_pfrd1`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
