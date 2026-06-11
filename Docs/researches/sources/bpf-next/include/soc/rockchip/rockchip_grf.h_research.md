# Research: sources/bpf-next/include/soc/rockchip/rockchip_grf.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/rockchip/rockchip_grf.h`
- Purpose: common Rockchip DDR type enumeration.
- Important symbols: `ROCKCHIP_DDRTYPE_*` values from DDR3 through LPDDR5.
- Dependencies: none.
- Integration role: shared semantic layer for interpreting SoC-specific GRF DDR type fields.
- Risks: enum values are hardware encodings, not arbitrary software IDs; consumers should not reorder or reinterpret them.
- Study notes: tiny but central to decoding the GRF headers above.
