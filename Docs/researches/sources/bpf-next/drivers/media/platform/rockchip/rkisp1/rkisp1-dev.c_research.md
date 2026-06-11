# Research: sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-dev.c

Source group: `group-002206-481fb96faa74`
Grouped report: `Docs/researches/groups/group-002206-481fb96faa74_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-dev.c`
Purpose: top-level `rkisp1` platform driver: SoC capability tables, IRQ topology, async sensor discovery, entity registration/link creation, clock/PM-domain setup, probe/remove, and runtime PM. Important symbols are `struct rkisp1_info`, the SoC-specific `*_isp_info` tables, `rkisp1_probe()`, `rkisp1_entities_register()`, `rkisp1_subdev_notifier_register()`, and `rkisp1_runtime_{suspend,resume}`.

Dependencies/integration: orchestrates CSI/ISP/resizer/capture/stats/params blocks, DT endpoint parsing, media graph creation, and optional i.MX8MP gasket handling. Risks/study notes: interrupt routing differs per SoC (`isrs[]` may map multiple logical lines onto one shared IRQ), optional `pclk` handling preserves i.MX8MP DT compatibility, and notifier parsing treats port 0 as CSI-2 and port 1 as parallel/BT656.
