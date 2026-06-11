# Research: sources/bpf-next/drivers/soc/loongson/loongson2_guts.c

Source group: `group-003288-3fc48f2d066c`
Grouped report: `Docs/researches/groups/group-003288-3fc48f2d066c_research.md`

## `sources/bpf-next/drivers/soc/loongson/loongson2_guts.c`
- Purpose: Loongson-2 GUTS platform driver that reads the SVR/chip-identification block and registers a `soc_device`.
- Important symbols/config: `struct scfg_guts`, global `guts`, `loongson2_soc_die[]` matcher, `loongson2_guts_get_svr()`, and `core_initcall(loongson2_guts_init)`.
- Dependencies/integration: DT match `loongson,ls2k-chipid`, MMIO resource 0, root-node `model`/`compatible`, and `soc_device_register()`.
- Risks/study notes: uses static global `soc_dev_attr`/`soc_dev`, so it is effectively singleton. Endianness is controlled by a DT boolean. Only one die pattern (`2K1000`) is visible here, so unknown SVRs fall back to generic `"Loongson"` family naming.
