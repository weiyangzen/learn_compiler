# Research: sources/bpf-next/drivers/acpi/acpi_configfs.c

Source group: `group-001018-965f294a31f0`
Grouped report: `Docs/researches/groups/group-001018-965f294a31f0_research.md`

## `sources/bpf-next/drivers/acpi/acpi_configfs.c`
- Purpose: exposes ACPI table loading/unloading through configfs, restricted to SSDTs.
- Important symbols: `struct acpi_table`, binary attribute `aml`, metadata attributes (`signature`, `length`, `oem_id`, etc.), `acpi_table_aml_write()`, `acpi_load_table()`, `acpi_unload_table()`, and configfs item/group types.
- Dependencies/integration: gated by `CONFIG_ACPI_CONFIGFS`, integrates with Linux lockdown (`security_locked_down(LOCKDOWN_ACPI_TABLES)`), configfs, and ACPICA dynamic table load/unload APIs.
- Risks/study notes: only `SSDT` signatures are accepted and header length must match payload size. Lifecycle is delicate: table unload happens on item drop, and ownership/freeing depends on configfs item lifetime; there is no explicit custom release hook visible here.
