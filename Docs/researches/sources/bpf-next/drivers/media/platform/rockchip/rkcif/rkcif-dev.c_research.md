# Research: sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-dev.c

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkcif/rkcif-dev.c`
Purpose: top-level platform driver for `rockchip-cif`, providing OF match tables, clock lists, probe/remove, runtime PM, async notifier binding, and shared IRQ fanout to DVP and MIPI backends. Important symbols are the SoC `rkcif_match_data` instances, `rkcif_probe()`, `rkcif_remove()`, `rkcif_isr()`, and the notifier callbacks.

Dependencies/integration: stitches together `rkcif-capture-dvp`, `rkcif-capture-mipi`, media-device/v4l2-device registration, reset control, GRF regmap lookup, and runtime PM. Risks/study notes: probe tolerates missing GRF by nulling `rkcif->grf`, runtime suspend asserts/deasserts reset before clocks are disabled, and registration order matters because DVP must be unwound if MIPI registration fails.
