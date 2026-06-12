# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-42.c

## Purpose
Verify -Wstringop-overflow a with destination pointer pointing either before the beginning or past the end of an object. It exercises string built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `strcpy`, `cpy_si_1_max`, `cpy_ui_1_max`, `cpy_sl_1_max`, `cpy_ul_1_max`, `diagnosed`, `cpy_si_min_m1`, `cpy_sl_min_m1`
- Local test entry points: `cpy_si_1_max`, `cpy_ui_1_max`, `cpy_sl_1_max`, `cpy_ul_1_max`, `cpy_si_min_m1`, `cpy_sl_min_m1`

## Control Flow
- Conditional branches gate the interesting call sites so the warning depends on range propagation or PHI/value selection instead of a single literal path.
- DejaGnu annotations encode the oracle inline, combining `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `strcpy`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O -Wall -Wno-array-bounds -Wno-restrict`.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.
- Existing `xfail` markers show known instability or target sensitivity, so behavior may legitimately differ until the underlying analyzer limitation is fixed.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O -Wall -Wno-array-bounds -Wno-restrict` in the file header.
- Diagnostic signal: 12 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `cpy_si_1_max`, `cpy_ui_1_max`, `cpy_sl_1_max`, `cpy_ul_1_max`, `cpy_si_min_m1`, `cpy_sl_min_m1`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
