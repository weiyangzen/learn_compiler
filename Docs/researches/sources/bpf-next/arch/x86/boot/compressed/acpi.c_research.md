# Research: sources/bpf-next/arch/x86/boot/compressed/acpi.c

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/acpi.c`
- Purpose: early ACPI discovery for the compressed boot environment, primarily locating the RSDP and, when enabled, extracting SRAT-based immovable memory regions for KASLR/hotremove constraints.
- Important symbols/configuration: `get_rsdp_addr()`, `bios_get_rsdp_addr()`, `efi_get_rsdp_addr()`, `scan_mem_for_rsdp()`, `count_immovable_mem_regions()`, global `immovable_mem[MAX_NUMNODES*2]`.
- Dependencies/integration: uses `efi.c` helpers, `boot_params_ptr`, command-line parsing, ACPI structure definitions from included headers, and conditional `CONFIG_RANDOMIZE_BASE && CONFIG_MEMORY_HOTREMOVE`.
- Integration role: feeds `boot_params_ptr->acpi_rsdp_addr` in `misc.c` and provides immovable-memory data consumed by compressed `kaslr.c`.
- Risks: raw physical memory walking and unchecked table pointers rely on firmware correctness; too many immovable regions aborts the feature; command-line `acpi=off` and `acpi=rsdt` materially alter behavior.
- Study notes: EFI lookup prefers `ACPI_20_TABLE_GUID`, then falls back to the older GUID; SRAT parsing only records non-hotpluggable memory affinity entries.
