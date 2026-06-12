# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-21-novec.c

## Purpose
PR middle-end/92312 - bogus -Wstringop-overflow storing into a trailing array backed by larger buffer It exercises trailing/flexible array members, vectorized or vector-sized stores, mixed positive/negative diagnostic coverage within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `sink`, `test_store_zero_length`, `test_store_flexarray`
- Local test entry points: `test_store_zero_length`, `test_store_flexarray`
- Key aggregate types: `struct S0`, `struct Sx`

## Control Flow
- `sink`/escape calls keep intermediates live so the optimizer cannot trivially fold away the object or store sequence under test.
- DejaGnu annotations encode the oracle inline, combining `bogus`, `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -fno-tree-vectorize -Wall -Wno-array-bounds`.
- Optimization level and vectorization flags are part of the integration point because prior regressions depended on transformed stores rather than raw source syntax.

## Risks
- Primary regression risk is false positives: the file encodes cases where GCC must avoid warning after pointer arithmetic, trailing-array layout reasoning, or optimizer rewrites.
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.
- Backend or optimization-dependent lowering can perturb diagnostics here because the testcase relies on post-gimplification memory accesses remaining analyzable.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -fno-tree-vectorize -Wall -Wno-array-bounds` in the file header.
- Diagnostic signal: 2 expected warnings, 2 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `test_store_zero_length`, `test_store_flexarray`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
