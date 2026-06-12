# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-28.c

## Purpose
PR middle-end/91582 - missing heap overflow detection for strcpy It exercises allocated object size tracking, string built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `INT_MIN`, `ATTR`, `__attribute__`, `alloca`, `calloc`, `malloc`, `alloc_size`, `alloc1`, `alloc2`, `strcpy`, `sink`, `offset`
- Local test entry points: `same_size_and_offset_idx_cst`, `different_size_and_offset_idx_cst`, `different_size_and_offset_idx_var`, `ptr_add_2`, `ptr_add_3`, `ptr_add_4`, `ptr_sub_from_end`
- Attributes/macros steering analysis: `__VA_ARGS__`
- Important macros: `INT_MAX`, `INT_MIN`, `ATTR`, `NOIPA`, `T`
- Local helper includes: `range.h`

## Control Flow
- Macro-generated functions expand a matrix of destination sizes, offsets, or copy lengths, so one source file covers many object-size states with line-specific expectations.
- Conditional branches gate the interesting call sites so the warning depends on range propagation or PHI/value selection instead of a single literal path.
- Loop structure is present, which matters because the testcase checks that warning reasoning survives or avoids loop-based simplification.
- `sink`/escape calls keep intermediates live so the optimizer cannot trivially fold away the object or store sequence under test.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Uses local testsuite helpers: `range.h`.
- Relies on GCC built-ins/libc-shaped declarations for `alloca`, `calloc`, `malloc`, `strcpy`, because warning logic is attached to those calls or their inferred object sizes.
- Attribute metadata is part of the dependency surface because GCC front-end annotations feed later object-size diagnostics.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall -Wno-array-bounds -ftrack-macro-expansion=0`.
- Also checks note emission, not just the primary warning, so callers can trace which concrete object or offset GCC selected.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.
- Existing `xfail` markers show known instability or target sensitivity, so behavior may legitimately differ until the underlying analyzer limitation is fixed.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall -Wno-array-bounds -ftrack-macro-expansion=0` in the file header.
- Diagnostic signal: 19 expected warnings, 0 guarded bogus-warning checks, and 10 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `same_size_and_offset_idx_cst`, `different_size_and_offset_idx_cst`, `different_size_and_offset_idx_var`, `ptr_add_2`, `ptr_add_3`, `ptr_add_4`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
