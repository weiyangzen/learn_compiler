# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-68.c

## Purpose
PR tree-optimization/97027 - missing warning on buffer overflow storing a larger scalar into a smaller array Verify overflow by aggregate stores. It exercises vectorized or vector-sized stores within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `A`, `Ac1`, `Ac2`, `Ac4`, `Ac8`, `Ac16`, `fac1`, `fac2`, `fac4`, `fac8`, `fac16`, `nowarn`
- Local test entry points: `nowarn`, `warn_comp_lit_zero`, `warn_comp_lit`, `warn_aggr_decl`, `warn_aggr_parm`, `warn_aggr_func`
- Key aggregate types: `struct AC1`, `struct AC2`, `struct AC3`, `struct AC4`, `struct AC5`, `struct AC8`, `struct AC16`
- Important macros: `A`

## Control Flow
- Each function is a minimal straight-line harness ending at the built-in or assignment that should warn, should not warn, or should emit notes.
- DejaGnu annotations encode the oracle inline, combining `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -fno-tree-vectorize`.
- Optimization level and vectorization flags are part of the integration point because prior regressions depended on transformed stores rather than raw source syntax.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.
- Backend or optimization-dependent lowering can perturb diagnostics here because the testcase relies on post-gimplification memory accesses remaining analyzable.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -fno-tree-vectorize` in the file header.
- Diagnostic signal: 32 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `nowarn`, `warn_comp_lit_zero`, `warn_comp_lit`, `warn_aggr_decl`, `warn_aggr_parm`, `warn_aggr_func`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
