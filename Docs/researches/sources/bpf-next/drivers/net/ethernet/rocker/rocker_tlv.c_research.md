# Research: sources/bpf-next/drivers/net/ethernet/rocker/rocker_tlv.c

Source group: `group-002634-11f2744ff1c7`
Grouped report: `Docs/researches/groups/group-002634-11f2744ff1c7_research.md`

## `sources/bpf-next/drivers/net/ethernet/rocker/rocker_tlv.c`
- Purpose: minimal TLV encoding/parsing implementation for the Rocker command/event ABI.
- Important symbols: `rocker_tlv_parse()` walks a flat TLV buffer into an indexed attribute table; `rocker_tlv_put()` appends an aligned TLV into a descriptor buffer.
- Dependencies: TLV layout helpers/macros from `rocker_tlv.h` and descriptor definitions from `rocker_hw.h` / `rocker.h`.
- Integration role: every command builder in `rocker_main.c` and `rocker_ofdpa.c` uses this file’s encoder; every event/response parser relies on its table-building parser.
- Risks: duplicate attribute types overwrite prior pointers in `tb[]`; no deep validation beyond basic bounds; caller-managed `desc_info->tlv_size` correctness is critical.
- Study notes: this file is intentionally tiny; most semantics live in the caller’s type-specific `ROCKER_TLV_*` constants and nesting discipline.
