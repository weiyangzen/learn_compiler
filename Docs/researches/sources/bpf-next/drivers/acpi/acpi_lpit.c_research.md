# Research: sources/bpf-next/drivers/acpi/acpi_lpit.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_lpit.c`
- Purpose: parses the Low Power Idle Table and exposes residency counters via sysfs, plus exports the system-memory residency-counter address.
- Important symbols: `struct lpit_residency_info`, separate `residency_info_mem`/`residency_info_ffh`, `lpit_read_residency_counter_us()`, `lpit_update_residency()`, `lpit_process()`, and `acpi_init_lpit()`.
- Dependencies/integration: uses ACPI LPIT contents, `cpu_subsys` root device, sysfs `cpuidle` group, MMIO reads or MSR reads depending on address space, and `tsc_khz` as a fallback frequency source.
- Risks/study notes: only the first suitable memory-backed and first FFH-backed entries are used. There is no explicit guard against zero-length LPIT entries in the walk loop, so malformed firmware could trap the parser. No teardown is visible because this is init-time global setup.
