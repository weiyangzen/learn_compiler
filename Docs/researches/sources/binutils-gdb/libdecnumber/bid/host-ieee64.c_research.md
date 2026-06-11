# Research: sources/binutils-gdb/libdecnumber/bid/host-ieee64.c

Source group: `group-000516-28ff02cab978`
Grouped report: `Docs/researches/groups/group-000516-28ff02cab978_research.md`

## `sources/binutils-gdb/libdecnumber/bid/host-ieee64.c`
Purpose: trivial host/IEEE copy helpers for 64-bit decimal values.

Important symbols/configuration:
- `__host_to_ieee_64`
- `__ieee_to_host_64`

Dependencies:
- `string.h`, `bid-dpd.h`, `decimal64.h`.

Integration role:
- Supplies the normalization hooks expected by `decimal64.c`; unlike 128-bit, no explicit word swap logic is present.

Risks:
- Same assumption as 32-bit: `_Decimal64` and `decimal64` must be byte-compatible for direct copy.

Study notes:
- The symmetry with `host-ieee32.c` highlights that only 128-bit representation needs special host-endian handling in visible code.
