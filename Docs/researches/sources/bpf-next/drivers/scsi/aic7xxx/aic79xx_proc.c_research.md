# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_proc.c

Source group: `group-003173-402fd471a114`
Grouped report: `Docs/researches/groups/group-003173-402fd471a114_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_proc.c`
- Purpose: `/proc`/`seq_file` support for inspecting controller state and optionally writing SEEPROM contents.
- Important symbols: `ahd_calc_syncsrate()` and `ahd_format_transinfo()` render negotiated transfer settings; `ahd_dump_target_state()` and `ahd_dump_device_state()` expose per-target/per-LUN queue state; `ahd_linux_show_info()` prints controller summary and EEPROM dump; `ahd_proc_write_seeprom()` validates checksum and writes a full `struct seeprom_config`.
- Dependencies: Linux `seq_file`, Linux SCSI target/device lookup, shared transfer-info structures, SEEPROM helpers (`ahd_acquire_seeprom`, `ahd_write_seeprom`, `ahd_read_seeprom`, `ahd_verify_cksum`).
- Integration role: diagnostic surface for administrators and developers; it reflects the runtime state maintained by the OSM and core negotiation logic.
- Risks: SEEPROM write path pauses the adapter and trusts the caller to provide exactly one valid `struct seeprom_config`; a bad but checksummed image can still reconfigure the board incorrectly.
- Study notes: useful for understanding how the driver interprets `ahd_transinfo` and per-device queue counters without reading raw structs.
