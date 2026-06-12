# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-56.c

## Purpose
PR middle-end/92942 - missing -Wstringop-overflow for allocations with a negative lower bound size It exercises allocated object size tracking, raw memory built-ins, string built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `usr_alloc1`, `__attribute__`, `alloc_size`, `usr_alloc2`, `malloc`, `memcpy`, `memset`, `strcpy`, `sink`, `malloc_uint_range_strcpy`, `malloc_uint16_anti_range_memset`, `malloc_int_strcpy`
- Local test entry points: `malloc_uint_range_strcpy`, `malloc_uint16_anti_range_memset`, `malloc_int_strcpy`, `vla_int_strcpy`, `usr_alloc1_int_strcpy`, `usr_alloc2_cst_ir_strcpy`, `usr_alloc2_ir_ir_strcpy`, `usr_alloc2_uint8_memset`, `malloc_int_memset`, `vla_int_memset`
- Attributes/macros steering analysis: `alloc_size (1`, `alloc_size (1, 2`
- Important macros: `SIZE_MAX`, `UINT8_MAX`, `UINT16_MAX`

## Control Flow
- Conditional branches gate the interesting call sites so the warning depends on range propagation or PHI/value selection instead of a single literal path.
- `sink`/escape calls keep intermediates live so the optimizer cannot trivially fold away the object or store sequence under test.
- DejaGnu annotations encode the oracle inline, combining `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Relies on GCC built-ins/libc-shaped declarations for `malloc`, `memcpy`, `memset`, `strcpy`, because warning logic is attached to those calls or their inferred object sizes.
- Attribute metadata is part of the dependency surface because GCC front-end annotations feed later object-size diagnostics.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall`.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.
- Existing `xfail` markers show known instability or target sensitivity, so behavior may legitimately differ until the underlying analyzer limitation is fixed.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall` in the file header.
- Diagnostic signal: 11 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `malloc_uint_range_strcpy`, `malloc_uint16_anti_range_memset`, `malloc_int_strcpy`, `vla_int_strcpy`, `usr_alloc1_int_strcpy`, `usr_alloc2_cst_ir_strcpy`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
