# Research: sources/bpf-next/drivers/soc/amlogic/meson-gx-socinfo.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/amlogic/meson-gx-socinfo.c`
- Purpose: built-in SoC identification for newer Meson GX-family parts using secure AO syscon registers.
- Important symbols: `soc_ids[]`, `soc_packages[]`, helpers translating `socinfo` fields into family/package strings, `meson_gx_socinfo_init()` registering a `soc_device`.
- Dependencies/config: `syscon_node_to_regmap`, DT node `"amlogic,meson-gx-ao-secure"`, `SOC_BUS`.
- Integration role: publishes SoC family/package/revision data to the generic `sys_soc` framework.
- Risks: if chip-id support is disabled or zero, init aborts early; string allocations are only partially unwound on registration failure.
- Study notes: package detection is mask-based, so the same major ID maps to multiple retail SKUs depending on pack bits.
