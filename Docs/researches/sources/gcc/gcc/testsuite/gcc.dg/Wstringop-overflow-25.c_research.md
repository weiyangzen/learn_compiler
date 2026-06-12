# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-25.c

## Purpose
PR middle-end/91582 - missing heap overflow detection for strcpy It exercises allocated object size tracking, string built-ins within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `INT_MIN`, `ATTR`, `__attribute__`, `alloca`, `calloc`, `malloc`, `alloc_size`, `alloc1`, `alloc2`, `alloc2_4`, `strcpy`, `sink`
- Local test entry points: `test_strcpy_alloca`, `test_strcpy_calloc`, `test_strcpy_malloc`, `test_strcpy_alloc1`, `test_strcpy_alloc2`, `test_strcpy_alloc2_4`, `test_strcpy_vla`, `test_strcpy_malloc_flexarray`
- Key aggregate types: `struct Flex`
- Attributes/macros steering analysis: `__VA_ARGS__`
- Important macros: `INT_MAX`, `INT_MIN`, `ATTR`, `NOIPA`, `S36`, `S`, `T`, `XUR`

## Control Flow
- Macro-generated functions expand a matrix of destination sizes, offsets, or copy lengths, so one source file covers many object-size states with line-specific expectations.
- Loop structure is present, which matters because the testcase checks that warning reasoning survives or avoids loop-based simplification.
- `sink`/escape calls keep intermediates live so the optimizer cannot trivially fold away the object or store sequence under test.
- DejaGnu annotations encode the oracle inline, combining `warning` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Uses local testsuite helpers: `range.h`.
- Relies on GCC built-ins/libc-shaped declarations for `alloca`, `calloc`, `malloc`, `strcpy`, because warning logic is attached to those calls or their inferred object sizes.
- Attribute metadata is part of the dependency surface because GCC front-end annotations feed later object-size diagnostics.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall -Wno-array-bounds -ftrack-macro-expansion=0`.

## Risks
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall -Wno-array-bounds -ftrack-macro-expansion=0` in the file header.
- Diagnostic signal: 51 expected warnings, 0 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `test_strcpy_alloca`, `test_strcpy_calloc`, `test_strcpy_malloc`, `test_strcpy_alloc1`, `test_strcpy_alloc2`, `test_strcpy_alloc2_4`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
