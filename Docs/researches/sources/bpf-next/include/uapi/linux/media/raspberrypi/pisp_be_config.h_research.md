# Research: sources/bpf-next/include/uapi/linux/media/raspberrypi/pisp_be_config.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/media/raspberrypi/pisp_be_config.h`
- Purpose: UAPI for Raspberry Pi PiSP back-end configuration; defines the full processing graph, per-block register payloads, tile descriptors, buffer address layouts, alignment rules, and multi-tile wrapper structs exposed to userspace.
- Important symbols/deps: Pulls in [`pisp_common.h`](#) for shared format/compress/BLC/WBG structs; key enums are `pisp_be_bayer_enable`, `pisp_be_rgb_enable`, `pisp_be_dirty`, `pisp_be_transform`, and `pisp_tile_edge`; top-level ABI is `struct pisp_be_config`, tiled ABI is `struct pisp_be_tiles_config`, with fixed fanout via `PISP_BACK_END_NUM_OUTPUTS`, `PISP_BACK_END_NUM_TILES`, many LUT sizes, and pervasive `__attribute__((packed))`.
- Integration/risk/study notes: This is a binary contract, so field order, widths, packing, and array sizing are critical; “dirty” flags imply partial reprogramming support, while `*_extra` fields mix non-register metadata with hardware config; study the relationship between enable bits, format structs, tile offsets/phases, and per-output branches because mismatches here would produce corrupted DMA, bad tiling, or block misconfiguration.
