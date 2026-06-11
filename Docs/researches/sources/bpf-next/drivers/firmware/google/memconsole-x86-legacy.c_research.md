# Research: sources/bpf-next/drivers/firmware/google/memconsole-x86-legacy.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/google/memconsole-x86-legacy.c`
Purpose: legacy x86 path that scans the EBDA for older Google BIOS memconsole headers. Important symbols are v1/v2 header layouts, `memconsole_ebda_init()`, DMI gating, and version-specific setup helpers. Dependencies: EBDA access (`get_bios_ebda()`, `phys_to_virt()`), ACPI/DMI presence, and shared memconsole APIs. Integration role: pre-coreboot-table firmware log export path for older x86 Google systems. Risks/study notes: scanning unstructured EBDA memory is heuristic; v2 length semantics are called out as misdocumented.
