# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-47.c

## Purpose
Verify that storing a bigger vector into smaller space is diagnosed. It exercises vectorized or vector-sized stores within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `__attribute__`, `__vector_size__`, `sink`, `nowarn_c32`, `compute_objsize`, `warn_c32`, `offset`, `writing`, `size`, `nowarn_i16_64`, `warn_i16_64`
- Local test entry points: `nowarn_c32`, `warn_c32`, `nowarn_i16_64`, `warn_i16_64`
- Attributes/macros steering analysis: `__vector_size__ (32`, `__vector_size__ (64`

## Control Flow
- `sink`/escape calls keep intermediates live so the optimizer cannot trivially fold away the object or store sequence under test.
- DejaGnu annotations encode the oracle inline, combining `message`, `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Attribute metadata is part of the dependency surface because GCC front-end annotations feed later object-size diagnostics.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2`.
- Also checks note emission, not just the primary warning, so callers can trace which concrete object or offset GCC selected.
- Optimization level and vectorization flags are part of the integration point because prior regressions depended on transformed stores rather than raw source syntax.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.
- Existing `xfail` markers show known instability or target sensitivity, so behavior may legitimately differ until the underlying analyzer limitation is fixed.
- Backend or optimization-dependent lowering can perturb diagnostics here because the testcase relies on post-gimplification memory accesses remaining analyzable.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2` in the file header.
- Diagnostic signal: 4 expected warnings, 0 guarded bogus-warning checks, and 2 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `nowarn_c32`, `warn_c32`, `nowarn_i16_64`, `warn_i16_64`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
