# Research: sources/gcc/libgcc/config/libbid/bid128_2_str_macros.h

## Purpose
This header implements macro-based helpers for splitting large decimal coefficients into manageable chunks and converting those chunks into digit strings during BID128 formatting. The design avoids function-call overhead in hot formatting paths by expanding arithmetic and table lookups inline.

## Important APIs/Data Structures
- Normalization macros: `__L0_Normalize_10to18`, `__L0_Normalize_10to9`.
- Chunk-splitting macros: `__L0_Split_MiDi_2`, `__L0_Split_MiDi_3`, `__L1_Split_MiDi_6`, `__L1_Split_MiDi_6_Lead`.
- Output macros: `__L0_MiDi2Str`, `__L0_MiDi2Str_Lead`.
- External data dependencies from `bid128_2_str.h`: `Twoto60_m_10to18`, `Twoto60`, `Inv_Tento9`, `Tento9`, `Tento6`, `Tento3`, and `midi_tbl`.

## Control Flow
The macros perform branchy arithmetic normalization and digit-group decomposition:
- Normalization macros add bias constants and detect carry/overflow into the next chunk.
- Split macros divide a number into 2-digit, 3-digit, or 6-digit "MiDi" groups using shifts, multiply-by-constant reciprocals, and correction steps.
- Leading variants suppress unnecessary leading zeros by selecting different emission paths based on magnitude.
- String macros fetch pre-rendered 3-character slices from `midi_tbl`, optionally trimming leading zeros for the first chunk.

## Dependencies
- The header assumes fixed-width integer typedefs and the external tables declared in `bid128_2_str.h`.
- It does not include headers directly, so callers must manage inclusion order and type availability.

## Integration Points
These macros are intended to be embedded inside BID128-to-string routines. They bridge the scalar tables in `bid128_2_str_tables.c` with higher-level formatting code by turning large coefficients into grouped decimal substrings efficiently.

## Risks
- Macro expansion can evaluate arguments multiple times and creates local identifiers with fixed names, so callers must pass side-effect-free expressions and avoid name collisions in unusual contexts.
- The arithmetic is optimized and non-obvious; portability bugs could surface if integer-width assumptions drift.
- Debugging is harder than with function-based helpers because the logic is preprocessor-expanded.

## Test/Build Signals
- No guards, asserts, or static checks validate the macro assumptions.
- Correctness is signaled indirectly through successful BID128 formatting and through inclusion with the proper supporting declarations.
- Regression tests should target leading-zero suppression and chunk-boundary values around `10^3`, `10^6`, `10^9`, and `10^18`.
