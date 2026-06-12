# Research: sources/gcc/gcc/config/sh/divtab-sh4.cc

## Purpose
This host generator produces the lookup tables used by SH2 through SH4 integer division helpers. It emits assembler tables for divisor normalization, table indexing, and normalized reciprocals.

## Important APIs/Data Structures
- `main()` drives the entire generation process.
- Scalar locals `i`, `j`, `q`, `r`, `err`, `max_err`, and `max_s_err` carry the reciprocal calculations and error tracking.
- Output labels include `LOCAL(div_table_clz)`, `LOCAL(div_table_ix)`, `LOCAL(zero_l)`, and `LOCAL(div_table)`.

## Control Flow
- The first phase emits a dummy `1/0` byte plus a positive-divisor lookup translating divisors into indices.
- The second byte table normalizes divisor magnitudes into the range expected by the reciprocal table.
- The final phase emits `.long` reciprocals for divisors `64..127`, using `ceil` on a scaled quotient and reporting maximum observed error.

## Dependencies
- Uses `<stdio.h>` and `<math.h>` from the host environment.
- Requires a working C library and math library for formatted output and `ceil`.
- Assumes the consumer understands the generated assembler labels and layout.

## Integration Points
- Regenerates static data consumed by SH backend or libgcc division support code.
- Separates the numeric derivation of reciprocal tables from handwritten assembly, which makes updates reproducible when the algorithm changes.

## Risks
- Floating-point-based table generation can be sensitive to accidental formula changes or host portability issues.
- Division-by-zero handling is intentionally represented by a dummy table entry that also participates in an unaligned-access path; that contract is subtle and backend-specific.
- The emitted tables are tightly coupled to the consuming runtime routines, so even small layout changes are dangerous.

## Test/Build Signals
- Expected build signal is successful host compilation and execution with libm linked in.
- Regression testing should diff emitted output against the checked-in target tables or run target-side division correctness tests.
- The reported maximum error comment is a lightweight diagnostic that can catch some algorithm drift.
