# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-35.c

## Purpose
Verify that calls to strcpy to write to an element of an array of pointers are not diagnosed (due to mistakenly using the size of the array as that of the destination). It exercises string built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `diagnosed`, `nowarn_a1_1`, `strcpy`, `nowarn_a2_2`, `nowarn_a3_3`, `nowarn_a4_4`, `nowarn_a5_5`, `nowarn_a6_6`, `nowarn_a10_10`
- Local test entry points: `nowarn_a1_1`, `nowarn_a2_2`, `nowarn_a3_3`, `nowarn_a4_4`, `nowarn_a5_5`, `nowarn_a6_6`, `nowarn_a10_10`

## Control Flow
- Each function is a minimal straight-line harness ending at the built-in or assignment that should warn, should not warn, or should emit notes.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `strcpy`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall`.

## Risks
- Risk centers on future changes to GCC object-size inference altering either the chosen warning class or the exact offset/size wording expected by the test.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall` in the file header.
- Diagnostic signal: 0 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `nowarn_a1_1`, `nowarn_a2_2`, `nowarn_a3_3`, `nowarn_a4_4`, `nowarn_a5_5`, `nowarn_a6_6`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
