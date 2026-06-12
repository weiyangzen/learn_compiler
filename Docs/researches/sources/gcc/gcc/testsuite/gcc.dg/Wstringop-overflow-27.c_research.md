# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-27.c

## Purpose
PR middle-end/91582 - missing heap overflow detection for strcpy PR middle-end/85484 - missing -Wstringop-overflow for strcpy with a string of non-const length It exercises allocated object size tracking, raw memory built-ins, string built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `calloc`, `malloc`, `memcpy`, `memset`, `strcpy`, `strlen`, `sink`, `test_memcpy_nowarn`, `test_memcpy_warn`, `test_memset_nowarn`, `test_memset_warn`, `test_strcpy_nowarn`
- Local test entry points: `test_memcpy_nowarn`, `test_memcpy_warn`, `test_memset_nowarn`, `test_memset_warn`, `test_strcpy_nowarn`, `test_strcpy_warn`

## Control Flow
- `sink`/escape calls keep intermediates live so the optimizer cannot trivially fold away the object or store sequence under test.
- DejaGnu annotations encode the oracle inline, combining `warning`, `message` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `calloc`, `malloc`, `memcpy`, `memset`, `strcpy`, `strlen`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall -Wno-array-bounds`.
- Also checks note emission, not just the primary warning, so callers can trace which concrete object or offset GCC selected.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.
- Existing `xfail` markers show known instability or target sensitivity, so behavior may legitimately differ until the underlying analyzer limitation is fixed.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall -Wno-array-bounds` in the file header.
- Diagnostic signal: 18 expected warnings, 0 guarded bogus-warning checks, and 4 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `test_memcpy_nowarn`, `test_memcpy_warn`, `test_memset_nowarn`, `test_memset_warn`, `test_strcpy_nowarn`, `test_strcpy_warn`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
