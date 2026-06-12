# Research: sources/cmake/Utilities/cmliblzma/liblzma/rangecoder/price_tablegen.c

## Purpose
Standalone generator that computes and prints the source for `price_table.c`, the precomputed range-coder price lookup table.

## Important APIs/data structures
- Local buffer: `static uint32_t rc_prices[RC_PRICE_TABLE_SIZE]`.
- Functions:
  - `init_price_table()`
  - `print_price_table()`
  - `main()`
- Build-time shims:
  - `BUILDING_PRICE_TABLEGEN`
  - `lzma_attr_visibility_hidden` stubbed away so the file can compile without `common.h`.

## Control flow
`main()` calls `init_price_table()` to approximate bit costs using repeated squaring and bit counting over reduced probability buckets, then `print_price_table()` emits a compilable C source file containing SPDX text, includes, and the formatted constant array. The generated output is intended to be checked into the tree as `price_table.c`.

## Dependencies
- Standard headers: `<inttypes.h>`, `<stdio.h>`.
- Includes `range_common.h` and `price.h`, but deliberately avoids the full liblzma common header set.

## Integration points
- Used only during maintenance or regeneration of `price_table.c`; it is not part of the runtime library path.
- Shares constants with the runtime headers so generated values follow current range-coder tuning.

## Risks
- If run with modified header constants and the result is not propagated consistently, the checked-in price table and runtime assumptions can diverge.
- The tool prints source text directly; downstream formatting or include-path expectations are baked into the generator.

## Test/build signals
- Build signal: file comment documents a standalone compilation command using `gcc -std=c99`.
- Runtime signal: successful execution prints a full source file to stdout; there is no error handling beyond standard process failure.
