# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-46.c

## Purpose
PR middle-end/97023 - missing warning on buffer overflow in chained mempcpy Verify that out of bounds writes by built-ins to objects through pointers returned by memchr() are diagnosed. It exercises allocated object size tracking, raw memory built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `memchr`, `malloc`, `memset`, `sink`, `nowarn_memchr_cst_memset_cst`, `nowarn_memchr_uint_memset_cst`, `nowarn_memchr_sz_memset_cst`, `nowarn_memchr_anti_range_memset_cst`, `warn_memchr_cst_memset_cst`, `warn_memchr_var_memset_cst`, `warn_memchr_var_memset_range`, `UR`
- Local test entry points: `nowarn_memchr_cst_memset_cst`, `nowarn_memchr_uint_memset_cst`, `nowarn_memchr_sz_memset_cst`, `nowarn_memchr_anti_range_memset_cst`, `warn_memchr_cst_memset_cst`, `warn_memchr_var_memset_cst`, `warn_memchr_var_memset_range`
- Local helper includes: `range.h`

## Control Flow
- Conditional branches gate the interesting call sites so the warning depends on range propagation or PHI/value selection instead of a single literal path.
- `sink`/escape calls keep intermediates live so the optimizer cannot trivially fold away the object or store sequence under test.
- DejaGnu annotations encode the oracle inline, combining `message`, `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Uses local testsuite helpers: `range.h`.
- Relies on GCC built-ins/libc-shaped declarations for `memchr`, `malloc`, `memset`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2`.
- Also checks note emission, not just the primary warning, so callers can trace which concrete object or offset GCC selected.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2` in the file header.
- Diagnostic signal: 5 expected warnings, 0 guarded bogus-warning checks, and 4 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `nowarn_memchr_cst_memset_cst`, `nowarn_memchr_uint_memset_cst`, `nowarn_memchr_sz_memset_cst`, `nowarn_memchr_anti_range_memset_cst`, `warn_memchr_cst_memset_cst`, `warn_memchr_var_memset_cst`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
