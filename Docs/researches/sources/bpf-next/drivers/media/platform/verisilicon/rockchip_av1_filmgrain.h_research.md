# Research: sources/bpf-next/drivers/media/platform/verisilicon/rockchip_av1_filmgrain.h

Source group: `group-002225-43420148b38e`
Grouped report: `Docs/researches/groups/group-002225-43420148b38e_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_av1_filmgrain.h`
- Purpose: declaration header for the AV1 film grain generators.
- Important symbols: `rockchip_av1_generate_luma_grain_block()`, `rockchip_av1_generate_chroma_grain_block()`.
- Dependencies: Linux integer types.
- Integration role: exposes the film-grain generation API to the rest of the Rockchip AV1 decoder path.
- Risks: function signatures use fixed multidimensional array pointers and raw coefficient arrays, so callers must match exact shapes.
- Study notes: the header is intentionally thin; the meaningful behavior is entirely in the `.c` implementation.
