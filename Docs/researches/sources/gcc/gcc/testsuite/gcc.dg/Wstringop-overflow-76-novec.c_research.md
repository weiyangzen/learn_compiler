# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-76-novec.c

## Purpose
Verify warnings and notes for MAX_EXPRs involving either pointers to distinct objects or one to a known object and the other to an unknown one.  Unlike for the same object, for unrelated objects the expected warnings and notes are the same as for MIN_EXPR: when the order of the objects in the address space cannot be determined the larger of them is assumed to be used.  (This is different for distinct struct members where the order is given.) The relational expressions are strictly invalid but that should be diagnosed by a separate warning. It exercises vectorized or vector-sized stores, pointer `MIN`/`MAX` expressions within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `MAX`, `it`, `max_a3_a5`, `max_b6_b4`, `max_A3_A5`, `max_B6_B4`
- Local test entry points: `max_a3_a5`, `max_b6_b4`, `max_A3_A5`, `max_B6_B4`
- Key aggregate types: `struct members`, `struct A3_5`, `struct B4_B6`
- Important macros: `MAX`

## Control Flow
- Each function is a minimal straight-line harness ending at the built-in or assignment that should warn, should not warn, or should emit notes.
- DejaGnu annotations encode the oracle inline, combining `message`, `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wno-array-bounds -fno-tree-vectorize`.
- Also checks note emission, not just the primary warning, so callers can trace which concrete object or offset GCC selected.
- Optimization level and vectorization flags are part of the integration point because prior regressions depended on transformed stores rather than raw source syntax.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.
- Existing `xfail` markers show known instability or target sensitivity, so behavior may legitimately differ until the underlying analyzer limitation is fixed.
- Backend or optimization-dependent lowering can perturb diagnostics here because the testcase relies on post-gimplification memory accesses remaining analyzable.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wno-array-bounds -fno-tree-vectorize` in the file header.
- Diagnostic signal: 5 expected warnings, 0 guarded bogus-warning checks, and 5 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `max_a3_a5`, `max_b6_b4`, `max_A3_A5`, `max_B6_B4`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
