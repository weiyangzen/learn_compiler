# Research: sources/bpf-next/drivers/soc/ux500/ux500-soc-id.c

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/ux500/ux500-soc-id.c`
- Purpose: early ux500/DBx500 SoC identification, SoC device registration, and sysfs exposure of ASIC process/family/revision/unique ID.
- Important symbols: `ux500_setup_id()`, `ux500_read_asicid()`, `db8500_read_soc_id()`, `soc_info_populate()`, `ux500_soc_device_init()`, `DEVICE_ATTR_RO(process)`.
- Dependencies/integration: uses CPU ID heuristics plus hardcoded physical addresses to locate ASIC ID, reads backup RAM via DT `ste,dbx500-backupram`, feeds entropy with unique ID, and registers a `soc_device`.
- Risks: calls `BUG()` if ASIC ID cannot be determined; hardware decoding is very platform-specific and hardcoded; init-only code allocates several strings that intentionally live for system lifetime.
- Study notes: it differentiates DB8500/8520/5500/9540 variants partly by MIDR and partly by probing alternate ASIC ID addresses.
