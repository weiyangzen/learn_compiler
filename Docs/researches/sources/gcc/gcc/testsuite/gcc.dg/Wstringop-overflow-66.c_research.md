# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-66.c

## Purpose
PR middle-end/97631 - bogus "writing one too many bytes" warning for memcpy with strlen argument It exercises allocated object size tracking, raw memory built-ins, string built-ins, mixed positive/negative diagnostic coverage within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `__attribute__`, `malloc`, `memcpy`, `memmove`, `memset`, `strcpy`, `strncpy`, `strlen`, `nowarn_strcpy`, `warn_strcpy`, `warn_strcpy_nz`, `warn_strcpy_nn`
- Local test entry points: `nowarn_strcpy`, `warn_strcpy`, `warn_strcpy_nz`, `warn_strcpy_nn`, `warn_strcpy_nz_nn`, `nowarn_strncpy_1`, `warn_strncpy`, `warn_strncpy_p1`, `warn_strncpy_nz`, `nowarn_memcpy`, `nowarn_memcpy_nz`, `nowarn_memcpy_nn`
- Attributes/macros steering analysis: `noipa`
- Important macros: `NOIPA`

## Control Flow
- Conditional branches gate the interesting call sites so the warning depends on range propagation or PHI/value selection instead of a single literal path.
- DejaGnu annotations encode the oracle inline, combining `warning`, `bogus` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `malloc`, `memcpy`, `memmove`, `memset`, `strcpy`, `strncpy`, `strlen`, because warning logic is attached to those calls or their inferred object sizes.
- Attribute metadata is part of the dependency surface because GCC front-end annotations feed later object-size diagnostics.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall`.

## Risks
- Primary regression risk is false positives: the file encodes cases where GCC must avoid warning after pointer arithmetic, trailing-array layout reasoning, or optimizer rewrites.
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall` in the file header.
- Diagnostic signal: 7 expected warnings, 6 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `nowarn_strcpy`, `warn_strcpy`, `warn_strcpy_nz`, `warn_strcpy_nn`, `warn_strcpy_nz_nn`, `nowarn_strncpy_1`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
