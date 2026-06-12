# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-7.c

## Purpose
Test to verify that --param ssa_name_def_chain_limit can be used to limit the maximum number of SSA_NAME assignments the warning follows. It exercises raw memory built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `__attribute__`, `memset`, `sink`, `g2`, `g3`, `g4`, `g5`, `g6`, `g7`, `g8`
- Local test entry points: `g2`, `g3`, `g4`, `g5`, `g6`, `g7`, `g8`
- Attributes/macros steering analysis: `noipa`
- Important macros: `NOIPA`

## Control Flow
- Conditional branches gate the interesting call sites so the warning depends on range propagation or PHI/value selection instead of a single literal path.
- `sink`/escape calls keep intermediates live so the optimizer cannot trivially fold away the object or store sequence under test.
- DejaGnu annotations encode the oracle inline, combining `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `memset`, because warning logic is attached to those calls or their inferred object sizes.
- Attribute metadata is part of the dependency surface because GCC front-end annotations feed later object-size diagnostics.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall -Wno-array-bounds --param ssa-name-def-chain-limit=5`.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall -Wno-array-bounds --param ssa-name-def-chain-limit=5` in the file header.
- Diagnostic signal: 4 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `g2`, `g3`, `g4`, `g5`, `g6`, `g7`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
