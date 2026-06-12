# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-36.c

## Purpose
Verify that casts between pointers and integers don't trigger false positives.  Test derived from Glibc's _dl_allocate_tls_storage() in dl-tls.c. It exercises allocated object size tracking, raw memory built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `_dl_allocate_tls_storage`, `malloc`, `constant_p`, `memset`
- Local test entry points: `_dl_allocate_tls_storage`

## Control Flow
- Each function is a minimal straight-line harness ending at the built-in or assignment that should warn, should not warn, or should emit notes.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `malloc`, `memset`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall -Wno-array-bounds`.

## Risks
- Risk centers on future changes to GCC object-size inference altering either the chosen warning class or the exact offset/size wording expected by the test.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall -Wno-array-bounds` in the file header.
- Diagnostic signal: 0 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `_dl_allocate_tls_storage`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
