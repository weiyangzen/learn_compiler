# Research: sources/bpf-next/drivers/soc/ti/k3-socinfo.c

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/ti/k3-socinfo.c`
- Purpose: reads K3 JTAG ID registers and registers a `soc_device` with family/revision/machine strings.
- Important symbols: `k3_soc_ids[]`, `k3_chipinfo_partno_to_names()`, `k3_chipinfo_variant_to_sr()`, `k3_chipinfo_probe()`, `k3_chipinfo_regmap_cfg`.
- Dependencies/integration: uses a single MMIO resource via regmap, DT compatible `ti,am654-chipid`, and `soc_device_register()` for sysfs-visible SoC metadata.
- Risks: part/revision mapping is table-driven and intentionally rejects unknown variants with `-ENODEV`; only J721E and AM62LX use explicit revision string tables, others assume a generic `SRx.0` pattern.
- Study notes: manufacturer bits are validated before decoding, so this is a strict TI-only probe path.
