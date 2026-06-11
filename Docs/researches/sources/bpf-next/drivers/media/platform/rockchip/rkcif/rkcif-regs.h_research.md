# Research: sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-regs.h

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-regs.h`
Purpose: register/bitfield catalog for the newer `rkcif` driver, covering DVP control/status bits, GRF fields, helper macros, and enum indices for abstract register tables. Important symbols are `RKCIF_XY_COORD`, the many `RKCIF_FORMAT_*` bitfields, `RK3568_GRF_*`, and the `enum rkcif_*_register_index` values used as indirect register IDs.

Dependencies/integration: consumed by all `rkcif` source files, especially the match-data register arrays in DVP/MIPI backends. Risks/study notes: register access is deliberately indirect via enum-indexed tables, so adding SoC support means filling these tables correctly; `RKCIF_REGISTER_NOTSUPPORTED` is a sentinel, not a real address.
