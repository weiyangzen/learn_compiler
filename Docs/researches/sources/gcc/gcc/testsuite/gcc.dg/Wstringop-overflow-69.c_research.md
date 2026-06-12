# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-69.c

## Purpose
PR tree-optimization/97027 - missing warning on buffer overflow storing a larger scalar into a smaller array Verify overflow by vector stores. It exercises vectorized or vector-sized stores within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `V`, `__attribute__`, `vector_size`, `C1`, `C2`, `C4`, `C8`, `C16`, `fc1`, `fc2`, `fc4`, `fc8`
- Local test entry points: `nowarn`, `warn_vec_lit`, `warn_vec_decl`, `warn_vec_parm`, `warn_vec_func`
- Attributes/macros steering analysis: `vector_size (N`
- Important macros: `V`, `C1`, `C2`, `C4`, `C8`, `C16`

## Control Flow
- Each function is a minimal straight-line harness ending at the built-in or assignment that should warn, should not warn, or should emit notes.
- DejaGnu annotations encode the oracle inline, combining `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Attribute metadata is part of the dependency surface because GCC front-end annotations feed later object-size diagnostics.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wno-psabi`.
- Optimization level and vectorization flags are part of the integration point because prior regressions depended on transformed stores rather than raw source syntax.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.
- Backend or optimization-dependent lowering can perturb diagnostics here because the testcase relies on post-gimplification memory accesses remaining analyzable.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wno-psabi` in the file header.
- Diagnostic signal: 24 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `nowarn`, `warn_vec_lit`, `warn_vec_decl`, `warn_vec_parm`, `warn_vec_func`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
