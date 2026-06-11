# Research: sources/bpf-next/drivers/soc/vt8500/wmt-socinfo.c

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/vt8500/wmt-socinfo.c`
- Purpose: registers soc-bus metadata for VIA/WonderMedia chips by decoding a single SCCID register.
- Important symbols: `chip_id_table[]`, `sccid_to_name()`, `wmt_socinfo_probe()`, `wmt_socinfo_remove()`.
- Dependencies/integration: DT compatible `via,vt8500-scc-id`, `devm_of_iomap()`, and `soc_device_register()`.
- Risks: revision decoding assumes SCCID revision bytes map to `A1`, `A2`, etc. via simple `-1` arithmetic; unknown chip IDs are accepted and reported as `"Unknown"`.
- Study notes: the driver sets `family`, `revision`, and raw hex `soc_id`, but does not populate `machine`.
