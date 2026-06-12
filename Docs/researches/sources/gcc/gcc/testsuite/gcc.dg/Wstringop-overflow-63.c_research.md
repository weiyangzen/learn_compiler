# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-63.c

## Purpose
PR middle-end/92936 - missing warning on a past-the-end store to a PHI Test case derived from gcc/opts-common.c. It exercises allocated object size tracking, raw memory built-ins, string built-ins, mixed positive/negative diagnostic coverage within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `f`, `candidates_list_and_hint`, `strlen`, `malloc`, `memcpy`
- Local test entry points: `candidates_list_and_hint`

## Control Flow
- Loop structure is present, which matters because the testcase checks that warning reasoning survives or avoids loop-based simplification.
- DejaGnu annotations encode the oracle inline, combining `bogus` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `strlen`, `malloc`, `memcpy`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall`.

## Risks
- Primary regression risk is false positives: the file encodes cases where GCC must avoid warning after pointer arithmetic, trailing-array layout reasoning, or optimizer rewrites.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall` in the file header.
- Diagnostic signal: 0 expected warnings, 1 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `candidates_list_and_hint`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
