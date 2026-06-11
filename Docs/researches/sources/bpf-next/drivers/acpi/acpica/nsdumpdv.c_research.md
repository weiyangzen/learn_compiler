# Research: sources/bpf-next/drivers/acpi/acpica/nsdumpdv.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/nsdumpdv.c`
- Purpose: obsolete debug helper for dumping device objects plus HID/ADR metadata.
- Important symbols: static `acpi_ns_dump_one_device`, `acpi_ns_dump_root_devices`.
- Important configuration: entire file is inert unless both `ACPI_OBSOLETE_FUNCTIONS` and debug output/debugger are enabled.
- Dependencies: `acpi_ns_dump_one_object`, `acpi_get_object_info`, `acpi_get_handle`, `acpi_ns_walk_namespace`.
- Integration role: legacy supplemental debug view layered on top of the general namespace dump code.
- Risks: marked in-file as obsolete; allocates object-info buffers for each device; no production relevance unless old debug configs are used.
- Study notes: traversal starts at `\_SB`; output is gated by `ACPI_LV_TABLES`.
