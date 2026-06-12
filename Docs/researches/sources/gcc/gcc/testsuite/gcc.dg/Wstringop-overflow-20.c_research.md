# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-20.c

## Purpose
PR tree-optimization/92226 - live nul char store to array eliminated Test to verify warnings are issued for overflow detected thanks to the enhancement committed on top of the fix for PR 92226. It exercises string built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `__attribute__`, `T`, `IDX`, `strlen`, `strcpy`
- Attributes/macros steering analysis: `noipa`
- Important macros: `NOIPA`, `T`
- Local helper includes: `strlenopt.h`

## Control Flow
- Macro-generated functions expand a matrix of destination sizes, offsets, or copy lengths, so one source file covers many object-size states with line-specific expectations.
- Conditional branches gate the interesting call sites so the warning depends on range propagation or PHI/value selection instead of a single literal path.
- DejaGnu annotations encode the oracle inline, combining `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Uses local testsuite helpers: `strlenopt.h`.
- Relies on GCC built-ins/libc-shaped declarations for `strlen`, `strcpy`, because warning logic is attached to those calls or their inferred object sizes.
- Attribute metadata is part of the dependency surface because GCC front-end annotations feed later object-size diagnostics.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall -Wno-array-bounds -ftrack-macro-expansion=0`.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.
- Existing `xfail` markers show known instability or target sensitivity, so behavior may legitimately differ until the underlying analyzer limitation is fixed.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall -Wno-array-bounds -ftrack-macro-expansion=0` in the file header.
- Diagnostic signal: 8 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
