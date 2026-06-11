# Research: sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-capture-mipi.c

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-capture-mipi.c`
Purpose: implements the CIF MIPI capture DMA side: output/input format tables, RK3568 register layout, per-stream register accessors, buffer queueing, stream programming, crop programming, ISR dispatch, and interface/stream registration. Important symbols are `mipi_out_fmts`, `mipi_in_fmts`, `rkcif_rk3568_vicap_mipi_match_data`, `rkcif_rk3568_mipi_ctrl0()`, and the per-interface/per-stream register mapping helpers.

Dependencies/integration: consumes `rkcif-common.h`, `rkcif-stream.c`, and `rkcif-interface.c`; it is registered/unregistered and IRQ-dispatched from `rkcif-dev.c`. Risks/study notes: only one MIPI block is described here (`mipi_num = 1`) but four virtual stream IDs are exposed; `ctrl0` programming is format-type driven and compact/raw packing support is per-format, so pixel-format table entries are effectively ABI for userspace capture behavior.
