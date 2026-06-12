# Research: sources/gcc/gcc/testsuite/gcc.dg/Wstringop-overflow-43.c

## Purpose
PR 96903 - bogus warning on memcpy at negative offset from array end It exercises raw memory built-ins, mixed positive/negative diagnostic coverage within a compile-only DejaGnu testcase so GCC's object-size and range reasoning keeps the expected warning behavior.

## Important APIs/Data Structures
- Calls under test: `UINT_MAX`, `memset`, `sink`, `T2`, `T1`, `nowarn_memset_array_cst`, `nowarn_memset_array_rng_int`, `SR`, `nowarn_memset_array_rng`, `UR`, `warn_memset_array_rng`, `nowarn_memset_anti_range`
- Local test entry points: `nowarn_memset_array_cst`, `nowarn_memset_array_rng_int`, `nowarn_memset_array_rng`, `T2`, `nowarn_memset_anti_range`, `warn_memset_reversed_range`
- Key aggregate types: `struct S`
- Important macros: `INT_MAX`, `INT_MIN`, `UINT_MAX`, `T2`, `T1`
- Local helper includes: `range.h`

## Control Flow
- Loop structure is present, which matters because the testcase checks that warning reasoning survives or avoids loop-based simplification.
- `sink`/escape calls keep intermediates live so the optimizer cannot trivially fold away the object or store sequence under test.
- DejaGnu annotations encode the oracle inline, combining `warning`, `bogus` expectations with the exact statement being validated.

## Dependencies
- Depends on DejaGnu directives such as `dg-do`, `dg-options`, and inline `dg-warning`/`dg-bogus`/`dg-message` markers interpreted by the GCC testsuite harness.
- Uses local testsuite helpers: `range.h`.
- Relies on GCC built-ins/libc-shaped declarations for `memset`, because warning logic is attached to those calls or their inferred object sizes.

## Integration Points
- Integrates with GCC warning passes that reason about object bounds, string lengths, and destination offsets under the compilation flags `-O2 -Wall -Wno-array-bounds -ftrack-macro-expansion=0`.

## Risks
- Primary regression risk is false positives: the file encodes cases where GCC must avoid warning after pointer arithmetic, trailing-array layout reasoning, or optimizer rewrites.
- A second risk is false negatives: if object-size propagation, PHI merging, or allocation-range tracking weakens, the expected overflow warnings disappear.
- Existing `xfail` markers show known instability or target sensitivity, so behavior may legitimately differ until the underlying analyzer limitation is fixed.

## Test/Build Signals
- Build signal: compile-only testcase, no runtime phase, with effective coverage driven by `-O2 -Wall -Wno-array-bounds -ftrack-macro-expansion=0` in the file header.
- Diagnostic signal: 10 expected warnings, 5 guarded bogus-warning checks, and 0 expected notes/messages.
- Entry-point signal: coverage is distributed across helper functions such as `nowarn_memset_array_cst`, `nowarn_memset_array_rng_int`, `nowarn_memset_array_rng`, `T2`, `nowarn_memset_anti_range`, `warn_memset_reversed_range`.
- Harness signal: success means the testsuite matches each inline `dg-*` directive exactly; wording changes in warning text can fail the test even when analysis remains conceptually correct.
