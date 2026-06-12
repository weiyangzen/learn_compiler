# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-72.c

## Purpose
PR middle-end/101854 - Invalid warning -Wstringop-overflow wrong argument It exercises multidimensional objects, mixed positive/negative diagnostic coverage within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `g`, `f`
- Local test entry points: `f`
- Key aggregate types: `struct A`

## Control Flow
- Each function is a minimal straight-line harness ending at the built-in or assignment that should warn, should not warn, or should emit notes.
- DejaGnu annotations encode the oracle inline, combining `bogus` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall`.

## Risks
- Primary regression risk is false positives: the file encodes cases where GCC must avoid warning after pointer arithmetic, trailing-array layout reasoning, or optimizer rewrites.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall` in the file header.
- Diagnostic signal: 0 expected warnings, 1 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `f`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
