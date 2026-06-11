# Research: sources/bpf-next/drivers/misc/smpro-errmon.c

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/smpro-errmon.c`
- Purpose: sysfs-facing error/event monitor for Ampere SMpro, reading RAS/error/event registers through a parent regmap.
- Important symbols: register maps for 48-byte CE/UE records, internal error groups (`list_smpro_int_error_hdr[]`), event register table `smpro_event_table[]`, and sysfs attribute generators `ERROR_OVERFLOW_RO`, `ERROR_RO`, `EVENT_RO`, `EVENT_DIMM_SYNDROME`.
- Core flow: `smpro_errmon_probe()` stores the parent regmap; reads are all on-demand through sysfs. Error/event reads typically fetch a register block and then clear status in firmware.
- Dependencies: `platform_device`, `regmap`, sysfs attribute groups; no interrupts or polling in this file.
- Integration role: surfaces firmware-owned RAS state as stable per-attribute sysfs files, including overflow bits, raw 48-byte records, internal SMpro/PMpro error words, and DIMM syndrome lookup by slot.
- Risks: sysfs reads have side effects by clearing events/errors; consumers must treat them as destructive reads. `smpro_error_data_read()` always emits `MAX_READ_BLOCK_LENGTH` bytes even if firmware reported a shorter record length, so trailing bytes are zero-padded rather than omitted.
- Study notes: the code is table-driven; understanding `smpro_error_table[]` and `list_smpro_int_error_hdr[]` gives most of the driver’s behavior. Boot-stage gating in `smpro_dimm_syndrome_read()` is the only extra protocol logic.
