# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-55.c

## Purpose
Verify that offsets in "anti-ranges" are handled correctly. It exercises raw memory built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `memset`, `sink`, `T`, `int_range_add_sub_`, `ruint_arint_add`, `warn_ptrdiff_anti_range_add`, `warn_int_anti_range`
- Local test entry points: `int_range_add_sub_`, `ruint_arint_add`, `warn_ptrdiff_anti_range_add`, `warn_int_anti_range`
- Important macros: `T`

## Control Flow
- Macro-generated functions expand a matrix of destination sizes, offsets, or copy lengths, so one source file covers many object-size states with line-specific expectations.
- Conditional branches gate the interesting call sites so the warning depends on range propagation or PHI/value selection instead of a single literal path.
- `sink`/escape calls keep intermediates live so the optimizer cannot trivially fold away the object or store sequence under test.
- DejaGnu annotations encode the oracle inline, combining `message`, `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `memset`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall -ftrack-macro-expansion=0 -fno-ipa-icf`.
- Also checks note emission, not just the primary warning, so callers can trace which concrete object or offset GCC selected.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall -ftrack-macro-expansion=0 -fno-ipa-icf` in the file header.
- Diagnostic signal: 4 expected warnings, 0 guarded bogus-warning checks, and 4 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `int_range_add_sub_`, `ruint_arint_add`, `warn_ptrdiff_anti_range_add`, `warn_int_anti_range`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
