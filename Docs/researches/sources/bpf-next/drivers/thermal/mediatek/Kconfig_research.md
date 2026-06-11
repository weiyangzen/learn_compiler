# Research: sources/bpf-next/drivers/thermal/mediatek/Kconfig

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/mediatek/Kconfig`
Defines the MediaTek thermal driver menu and feature toggles for AUXADC thermal, LVTS thermal, and LVTS debugfs. Integration is purely build-time: `MTK_THERMAL` gates the subtree, `MTK_SOC_THERMAL` and `MTK_LVTS_THERMAL` drive object selection, and dependencies are `THERMAL_OF`, `HAS_IOMEM`, and `DEBUG_FS`.
