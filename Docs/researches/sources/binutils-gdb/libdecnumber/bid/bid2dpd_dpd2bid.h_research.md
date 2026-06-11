# Research: sources/binutils-gdb/libdecnumber/bid/bid2dpd_dpd2bid.h

Source group: `group-000516-28ff02cab978`
Grouped report: `Docs/researches/groups/group-000516-28ff02cab978_research.md`

## `sources/binutils-gdb/libdecnumber/bid/bid2dpd_dpd2bid.h`
Purpose: static lookup data for BID<->DPD decimal encoding conversion and reciprocal-based scaling. This is table-driven infrastructure, not executable logic.

Important symbols/configuration:
- `reciprocals10_128`, `recip_scale`: 128-bit reciprocal constants and associated binary scaling for division by powers of 10.
- `short_recip_scale`, `reciprocals10_64`: smaller reciprocal tables for shorter paths.
- `d2b`, `d2b2`, `d2b3`, `d2b4`, `d2b5`, `d2b6`: DPD digit-group to binary-coded decimal-like numeric expansions at increasing decimal place offsets.
- `b2d`, `b2d2`, `b2d3`, `b2d4`, `b2d5`: inverse mappings from encoded binary digit groups back to packed DPD fragments, with left shifts pre-applied for placement.

Dependencies:
- Relies on typedefs like `UINT64`, `UINT128`, `unsigned long long` from surrounding libdecnumber headers.
- Consumed by BID/DPD conversion code via direct indexing.

Integration role:
- Central performance mechanism for decimal conversion routines: avoids repeated arithmetic/bit-manipulation by using precomputed tables.
- Pre-shifted variants (`b2d2`...`b2d5`, `d2b2`...`d2b6`) suggest assembly of multi-declet values without runtime multiply/shift overhead.

Risks:
- Extremely correctness-sensitive: one wrong constant silently corrupts decimal encoding.
- Large static tables increase object size and make review difficult.
- Assumes callers use correct index ranges and matching endian/layout expectations.

Study notes:
- Read this alongside visible wrapper functions in `decimal{32,64,128}.c` and `bid-dpd.h` to see where BID/DPD conversion enters.
- The table family naming is the main guide: `d2b*` is DPD-to-BID-oriented expansion, `b2d*` is BID-to-DPD-oriented packing.
