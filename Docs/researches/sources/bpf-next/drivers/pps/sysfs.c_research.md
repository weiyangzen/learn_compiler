# Research: sources/bpf-next/drivers/pps/sysfs.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/sysfs.c`
Purpose: sysfs view for PPS sources. Important symbols: read-only attributes `assert`, `clear`, `mode`, `echo`, `name`, `path`, and exported `pps_groups[]`. Dependencies/integration: attached by the PPS core class to each `pps_device`. Risks/study notes: this file uses `sprintf()` rather than `sysfs_emit()`, and it reads device state without explicit locking, so values are observational rather than strongly serialized.
