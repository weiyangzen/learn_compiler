# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-65.c

## Purpose
PR middle-end/96963 - -Wstringop-overflow false positive with -ftree-vectorize when assigning consecutive char struct members It exercises trailing/flexible array members, vectorized or vector-sized stores, mixed positive/negative diagnostic coverage within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `sink`, `nowarn_char_assign`, `nowarn_char_array_assign`, `warn_char_array_assign_interior`, `warn_char_array_assign_trailing`, `char`, `nowarn_short_assign`, `nowarn_short_array_assign`
- Local test entry points: `nowarn_char_assign`, `nowarn_char_array_assign`, `warn_char_array_assign_interior`, `warn_char_array_assign_trailing`, `nowarn_short_assign`, `nowarn_short_array_assign`
- Key aggregate types: `struct members`, `struct Char`, `struct Short`

## Control Flow
- `sink`/escape calls keep intermediates live so the optimizer cannot trivially fold away the object or store sequence under test.
- DejaGnu annotations encode the oracle inline, combining `bogus`, `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall -ftree-vectorize`.
- Exercises front-end `access` attributes feeding middle-end diagnostics for user-defined functions, which connects declaration metadata to warning emission.
- Optimization level and vectorization flags are part of the integration point because prior regressions depended on transformed stores rather than raw source syntax.

## Risks
- Primary regression risk is false positives: the file encodes cases where GCC must avoid warning after pointer arithmetic, trailing-array layout reasoning, or optimizer rewrites.
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.
- Backend or optimization-dependent lowering can perturb diagnostics here because the testcase relies on post-gimplification memory accesses remaining analyzable.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall -ftree-vectorize` in the file header.
- Diagnostic signal: 2 expected warnings, 2 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `nowarn_char_assign`, `nowarn_char_array_assign`, `warn_char_array_assign_interior`, `warn_char_array_assign_trailing`, `nowarn_short_assign`, `nowarn_short_array_assign`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
