# Research: sources/gcc/libgcc/config/libbid/bid128_2_str.h

## Purpose
This header is a narrow declaration surface for BID128-to-string support data. It does not implement formatting itself; it publishes shared constants so formatting code and macro expansions can use a single definition source.

## Important APIs/Data Structures
- `extern UINT64 Twoto60_m_10to18`, `Twoto60`, `Inv_Tento9`, `Twoto30_m_10to9`, `Tento9`, `Tento6`, `Tento3`: scalar constants used during decimal chunk normalization and splitting.
- `extern char midi_tbl[1000][3]`: table of zero-padded three-digit strings.
- `extern UINT64 mod10_18_tbl[9][128]`: precomputed decomposition data related to `10^18` chunking.

## Control Flow
There is no runtime control flow in this file. Its role is to make data symbols visible so downstream formatting code can normalize values, split large coefficients into 3-digit groups, and map those groups to printable characters.

## Dependencies
- The declarations assume `UINT64` and `UINT32` are already defined before inclusion; this header itself provides no include directives.
- The corresponding definitions live in `bid128_2_str_tables.c`.

## Integration Points
This header is the contract between `bid128_2_str_tables.c` and formatting logic such as the macros in `bid128_2_str_macros.h`. Any source that performs BID128 decimal string rendering can include it to access the shared tables without duplicating definitions.

## Risks
- Because the header omits its own includes, consumers must establish type definitions in the right order.
- The `midi_tbl` declaration uses non-const `char` while the visible definition in the tables file is `const char`, which may rely on compiler tolerance and is worth watching.

## Test/Build Signals
- The minimal header surface suggests correctness is mainly verified indirectly through successful inclusion and linkage.
- Build failures here would likely show up as missing type definitions or mismatched symbol declarations during compilation/linking.
