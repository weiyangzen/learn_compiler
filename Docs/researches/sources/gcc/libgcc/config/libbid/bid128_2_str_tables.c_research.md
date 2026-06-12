# Research: sources/gcc/libgcc/config/libbid/bid128_2_str_tables.c

## Purpose
This file defines the shared constant tables used by BID128 decimal-to-string support. It complements `bid128_2_str.h` and `bid128_2_str_macros.h` by supplying the actual data for coefficient normalization, chunk splitting, and pre-rendered 3-digit text emission.

## Important APIs/Data Structures
- Scalar constants: `Twoto60_m_10to18`, `Twoto60`, `Inv_Tento9`, `Twoto30_m_10to9`, `Tento9`, `Tento6`, `Tento3`.
- `const char midi_tbl[1000][3]`: dense lookup table mapping values `000` through `999` to fixed-width digit triplets.
- `const UINT64 mod10_18_tbl[9][128]`: large precomputed decomposition table for `10^18`-based chunk handling.
- Includes `bid_internal.h`, indicating it uses the same base integer types and wide-arithmetic conventions as the rest of libbid.

## Control Flow
There is no executable control flow in this translation unit. It contributes initialized global data that the formatting macros index at runtime. The table organization shows the intended usage pattern: normalize large chunks with the scalar constants, split them into 3-digit groups, then emit digits by copying directly from `midi_tbl`.

## Dependencies
- Includes `bid_internal.h` for integer typedefs and common libbid definitions.
- Serves the declarations in `bid128_2_str.h` and the macro logic in `bid128_2_str_macros.h`.

## Integration Points
This file is the storage backend for BID128 string formatting support. Any formatting implementation that includes the associated header/macro pair ultimately links against these symbols to avoid runtime recomputation of common decimal constants and text fragments.

## Risks
- `midi_tbl` and `mod10_18_tbl` are large hand-materialized datasets; indexing mistakes elsewhere or accidental edits here could break formatting broadly.
- The scalar constants encode reciprocal and offset tricks used by the macros, so even small value changes would have nonlocal effects.
- The declaration/definition constness mismatch with `bid128_2_str.h` is a minor interface smell to keep in mind.

## Test/Build Signals
- No verification code exists in the file itself.
- The strongest build signal is simple linkage: consumers expect these exact symbol names and shapes.
- Formatting regression tests that cover many coefficient sizes and leading-zero cases are the practical way to validate this data set.
