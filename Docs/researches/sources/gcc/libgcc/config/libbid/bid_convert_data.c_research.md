# Research: sources/gcc/libgcc/config/libbid/bid_convert_data.c

## Purpose
`bid_convert_data.c` is a pure data translation-unit that packages precomputed tables used by decimal conversion code. It avoids runtime recomputation for common base-conversion and formatting steps.

## Important APIs/Data Structures
- `const UINT32 convert_table[5][128][2]`
  - Documented in-file as `convert_table[j][k][i] = digit i (base 10^8) of k*2^(26+7*j)`.
  - This is a structured lookup table for turning scaled binary powers into decimal chunks.
- `const UINT8 packed_10000_zeros[]`
  - Zero-padding payload used for formatting or chunked decimal emission.
- `const SINT8 factors[1024][2]`
  - Compact lookup table indexed by a 10-bit value; the symbol name suggests small factor metadata used by conversion helpers.

## Control Flow
There is no executable control flow in this file. The effective flow is table-driven:
1. Other routines choose an index based on exponent, chunk position, or packed digit state.
2. They fetch precomputed chunk data from one of these arrays.
3. Formatting or coefficient-reconstruction logic proceeds without expensive runtime decomposition.

Because the file is all static data, correctness depends on consumers using the exact expected index conventions.

## Dependencies
- Includes `bid_internal.h` only for integer typedefs and common declarations.
- No local helper functions or additional headers are used.

## Integration Points
- `bid_conf.h` exports these arrays under prefixed names such as `__bid_convert_table`, `__bid_packed_10000_zeros`, and `__bid_factors`.
- The table shapes and names indicate integration with string conversion and decimal formatting code elsewhere in `libbid`. That inference is strongest for `convert_table` and `packed_10000_zeros`.

## Risks
- These tables are opaque and index-sensitive. A single bad constant or off-by-one consumer index would produce wrong decimal text without obvious crashes.
- There are no local invariants or assertions in this file; correctness is entirely externalized to generator discipline and downstream tests.
- `factors[1024][2]` is compact enough that a consumer could misinterpret signedness or semantic meaning if declarations drift.

## Test/Build Signals
- Build-time signal is simple: this unit should compile cleanly anywhere `bid_internal.h` is available.
- Runtime confidence should come from decimal formatting and round-trip conversion tests, especially around powers of two, long zero padding, and chunk boundaries derived from `10^8` or `10^4` packing assumptions.
