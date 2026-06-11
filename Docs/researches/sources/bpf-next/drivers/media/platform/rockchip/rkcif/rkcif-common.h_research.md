# Research: sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-common.h

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-common.h`
Purpose: central type/configuration header for the newer `rkcif` driver, defining interface/stream IDs, format descriptors, per-stream DMA state, per-interface subdevice state, SoC match-data, and the top-level `rkcif_device`. Important symbols include `struct rkcif_input_fmt`, `struct rkcif_output_fmt`, `struct rkcif_stream`, `struct rkcif_interface`, `struct rkcif_{dvp,mipi}_match_data`, and `struct rkcif_match_data`.

Dependencies/integration: shared by every `rkcif` compilation unit and tied to Linux media/V4L2/vb2 core types. Risks/study notes: unions in format structs mean DVP and MIPI metadata are mutually exclusive interpretations; `interfaces[]` is sized by enum layout, and `has_ids`/`has_scaler` in match data materially change how many streams exist and how registers are programmed.
