# Research: sources/bpf-next/lib/zstd/compress/zstd_ldm_geartab.h

Source group: `group-003992-410e810a110b`
Grouped report: `Docs/researches/groups/group-003992-410e810a110b_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_ldm_geartab.h`
Purpose: provides the 256-entry constant lookup table for the gear rolling hash used by LDM split detection.

Important symbols/configuration:
- `static UNUSED_ATTR const U64 ZSTD_ldm_gearTab[256]`.

Dependencies/integration:
- Included only for `U64` and `UNUSED_ATTR`; consumed by `ZSTD_ldm_gear_reset()` and `ZSTD_ldm_gear_feed()`.

Risks:
- Pure data table; main risk is accidental modification, since LDM split distribution quality depends on these constants.

Study notes:
- No logic here; treat as algorithmic tuning data.
- Because it is `static` in the header, each translation unit including it gets its own internal copy.
