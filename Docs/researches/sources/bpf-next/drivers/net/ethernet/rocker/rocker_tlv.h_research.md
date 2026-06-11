# Research: sources/bpf-next/drivers/net/ethernet/rocker/rocker_tlv.h

Source group: `group-002634-11f2744ff1c7`
Grouped report: `Docs/researches/groups/group-002634-11f2744ff1c7_research.md`

## `sources/bpf-next/drivers/net/ethernet/rocker/rocker_tlv.h`
- Purpose: inline TLV ABI helpers and iteration macros for Rocker descriptors.
- Important symbols: alignment constants (`ROCKER_TLV_ALIGNTO`, `ROCKER_TLV_HDRLEN`), iterators (`rocker_tlv_for_each`, `rocker_tlv_for_each_nested`), typed getters/putters, nesting helpers (`rocker_tlv_nest_start/end/cancel`), and descriptor parsers (`rocker_tlv_parse_desc()`).
- Dependencies: `struct rocker_tlv` and `struct rocker_desc_info` from Rocker headers.
- Integration role: establishes the binary contract used by both driver core and OF-DPA world. Its helper API hides padding/alignment details from most call sites.
- Risks: getters cast directly into payload memory with no per-field length checks; callers must ensure endian correctness and valid alignment; nested cancel simply rewinds `tlv_size`, so any caller state derived from partially built payloads must be reset separately.
- Study notes: `tlv->len` includes header but not outer alignment padding; `rocker_tlv_total_size()` is what actually advances storage.
