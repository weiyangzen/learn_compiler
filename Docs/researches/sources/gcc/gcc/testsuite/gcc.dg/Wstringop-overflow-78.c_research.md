# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-78.c

## Purpose
PR middle-end/102453 - buffer overflow by atomic built-ins not diagnosed Verify that out-of-bounds accesses by atomic functions are diagnosed with optimization enabled. It exercises atomic built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `__attribute__`, `add_fetch`, `__atomic_add_fetch`, `sub_fetch`, `__atomic_sub_fetch`, `and_fetch`, `__atomic_and_fetch`, `or_fetch`, `__atomic_or_fetch`, `xor_fetch`, `__atomic_xor_fetch`, `nand_fetch`
- Local test entry points: `nowarn_atomic_add_fetch`, `warn_atomic_add_fetch`, `nowarn_atomic_sub_fetch`, `warn_atomic_sub_fetch`, `nowarn_atomic_and_fetch`, `warn_atomic_and_fetch`, `nowarn_atomic_or_fetch`, `warn_atomic_or_fetch`, `nowarn_atomic_xor_fetch`, `warn_atomic_xor_fetch`, `nowarn_atomic_nand_fetch`, `warn_atomic_nand_fetch`
- Attributes/macros steering analysis: `noipa`
- Important macros: `NOIPA`

## Control Flow
- `sink`/escape calls keep intermediates live so the optimizer cannot trivially fold away the object or store sequence under test.
- DejaGnu annotations encode the oracle inline, combining `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `__atomic_add_fetch`, `__atomic_sub_fetch`, `__atomic_and_fetch`, `__atomic_or_fetch`, `__atomic_xor_fetch`, `__atomic_nand_fetch`, `__atomic_exchange`, `__atomic_exchange_n`, `__atomic_compare_exchange`, because warning logic is attached to those calls or their inferred object sizes.
- Attribute metadata is part of the dependency surface because GCC front-end annotations feed later object-size diagnostics.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O3 -Wall -ftrack-macro-expansion=0`.
- Exercises front-end `access` attributes feeding middle-end diagnostics for user-defined functions, which connects declaration metadata to warning emission.
- Optimization level and vectorization flags are part of the integration point because prior regressions depended on transformed stores rather than raw source syntax.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.
- Backend or optimization-dependent lowering can perturb diagnostics here because the testcase relies on post-gimplification memory accesses remaining analyzable.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O3 -Wall -ftrack-macro-expansion=0` in the file header.
- Diagnostic signal: 108 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `nowarn_atomic_add_fetch`, `warn_atomic_add_fetch`, `nowarn_atomic_sub_fetch`, `warn_atomic_sub_fetch`, `nowarn_atomic_and_fetch`, `warn_atomic_and_fetch`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
