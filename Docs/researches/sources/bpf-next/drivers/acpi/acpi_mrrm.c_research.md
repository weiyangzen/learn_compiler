# Research: sources/bpf-next/drivers/acpi/acpi_mrrm.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_mrrm.c`
- Purpose: parses the ACPI MRRM table and exports discovered memory ranges plus local/remote region IDs via sysfs under `acpi/memory_ranges`.
- Important symbols: `max_mem_region`, exported `acpi_mrrm_max_mem_region()`, internal `struct mrrm_mem_range_entry`, `acpi_parse_mrrm()`, `RANGE_ATTR` helpers, `add_boot_memory_ranges()`, and `device_initcall(mrrm_init)`.
- Dependencies/integration: depends on new ACPI MRRM table definitions, node discovery via zone intersection, and sysfs object creation under `acpi_kobj`.
- Risks/study notes: missing region IDs are stored into `u8` fields using `-1`, so user-visible output will read as `255`, not `-1`. Table walking trusts entry lengths aggressively; malformed firmware would be high-risk here.
