# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-fu.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-fu.c`
- Purpose: shared fetch-unit programming helpers and default ops implementation.
- Important symbols: pixel-format table, `dc_fu_common_ops`, `dc_fu_common_hw_init()`, source-buffer/stride/base-address helpers, layerblend linkage helpers.
- Dependencies: regmap, bitfield helpers, `dc-pe.h`, DRM fourcc definitions.
- Integration role: abstracts the common register programming sequence shared by FetchLayer and FetchWarp blocks.
- Risks: pixel-format lookup only contains `DRM_FORMAT_XRGB8888`; if a caller requests an unsupported format, `bits`/`shifts` outputs may remain untouched.
- Study notes: burst length is derived from the alignment of the DMA base address and capped between 8 and 128 bytes.
