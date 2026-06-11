# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_proc.c

Source group: `group-003175-02b13478de3e`
Grouped report: `Docs/researches/groups/group-003175-02b13478de3e_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_proc.c`
- Purpose: `/proc`-style introspection and SEEPROM write support for the Linux driver.
- Important symbols/config: `ahc_linux_show_info()`, `ahc_proc_write_seeprom()`, `ahc_dump_target_state()`, `ahc_dump_device_state()`, sync-rate formatting helpers.
- Dependencies/integration: uses transport state from core (`ahc_fetch_transinfo`, `ahc_controller_info`) plus Linux SCSI objects in `platform_data->starget`; SEEPROM write path depends on PCI/VL register layouts and checksum helpers.
- Notable behavior: info dump exposes EEPROM contents, target negotiation user/goal/current settings, and per-LUN queue statistics from `struct ahc_linux_device`.
- Risks/study notes: SEEPROM write path pauses the chip and writes raw `struct seeprom_config` images after checksum validation only; this is powerful but dangerous, and adapter-type handling is intentionally narrow.
