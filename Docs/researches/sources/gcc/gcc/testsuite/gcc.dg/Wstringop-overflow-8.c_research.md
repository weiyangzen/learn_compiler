# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-8.c

## Purpose
PR tree-optimization/79220 - missing -Wstringop-overflow= on a memcpy overflow with a small power-of-2 size It exercises raw memory built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `memcpy`, `memmove`, `memset`, `test_memcpy_lit_2`, `test_memcpy_lit_4`, `test_memmove_lit_8`, `test_memcpy_ptr_2`, `test_memcpy_ptr_4`, `test_memcpy_ptr_8`, `test_memmove_ptr`, `test_memset_2`, `test_memset_4`
- Local test entry points: `test_memcpy_lit_2`, `test_memcpy_lit_4`, `test_memmove_lit_8`, `test_memcpy_ptr_2`, `test_memcpy_ptr_4`, `test_memcpy_ptr_8`, `test_memmove_ptr`, `test_memset_2`, `test_memset_4`, `test_memset_8`

## Control Flow
- Each function is a minimal straight-line harness ending at the built-in or assignment that should warn, should not warn, or should emit notes.
- DejaGnu annotations encode the oracle inline, combining `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `memcpy`, `memmove`, `memset`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wno-array-bounds -Wstringop-overflow`.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wno-array-bounds -Wstringop-overflow` in the file header.
- Diagnostic signal: 10 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `test_memcpy_lit_2`, `test_memcpy_lit_4`, `test_memmove_lit_8`, `test_memcpy_ptr_2`, `test_memcpy_ptr_4`, `test_memcpy_ptr_8`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
