# Research: sources/bpf-next/drivers/md/dm-vdo/numeric.h

Source group: `group-002088-dea1fb549f9f`
Grouped report: `Docs/researches/groups/group-002088-dea1fb549f9f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/numeric.h`
- Purpose: inline little-endian encode/decode helpers that read/write fields from buffers while advancing an offset cursor.
- Important symbols/config:
  - `decode_/encode_s64_le`, `u64`, `s32`, `u32`, `u16`.
- Dependencies/integration:
  - Uses kernel unaligned helpers; suitable for packed on-disk/on-wire formats.
- Risks:
  - No bounds checking on `buffer` or `offset`; caller must ensure sufficient space.
- Study notes:
  - API pattern is symmetric and cursor-based, useful for compact binary serializers.
