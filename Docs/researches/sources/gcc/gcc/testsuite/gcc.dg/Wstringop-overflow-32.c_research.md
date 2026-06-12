# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-32.c

## Purpose
PR middle-end/93829 - bogus -Wstringop-overflow on memcpy of a struct with a pointer member from another with a long string It exercises raw memory built-ins, mixed positive/negative diagnostic coverage within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `memcpy`, `test_lit_decl`, `test_str_decl`, `test_lit_ssa`, `test_str_ssa`
- Local test entry points: `test_lit_decl`, `test_str_decl`, `test_lit_ssa`, `test_str_ssa`
- Key aggregate types: `struct with`, `struct S`
- Important macros: `S40`

## Control Flow
- Conditional branches gate the interesting call sites so the warning depends on range propagation or PHI/value selection instead of a single literal path.
- DejaGnu annotations encode the oracle inline, combining `bogus` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `memcpy`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall`.

## Risks
- Primary regression risk is false positives: the file encodes cases where GCC must avoid warning after pointer arithmetic, trailing-array layout reasoning, or optimizer rewrites.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall` in the file header.
- Diagnostic signal: 0 expected warnings, 4 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `test_lit_decl`, `test_str_decl`, `test_lit_ssa`, `test_str_ssa`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
