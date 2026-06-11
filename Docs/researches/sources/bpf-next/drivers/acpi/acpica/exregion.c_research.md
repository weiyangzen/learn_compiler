# Research: sources/bpf-next/drivers/acpi/acpica/exregion.c

Source group: `group-001024-cc18feaa9766`
Grouped report: `Docs/researches/groups/group-001024-cc18feaa9766_research.md`

## `sources/bpf-next/drivers/acpi/acpica/exregion.c`
- Purpose: provides default address-space handlers for opregions: system memory, system I/O, PCI config, CMOS, PCI BAR, data table.
- Important symbols/config: `acpi_ex_system_memory_space_handler` caches mappings in `struct acpi_mem_space_context`/`acpi_mem_mapping`; width validation supports 8/16/32/64-bit accesses and optional `ACPI_MISALIGNMENT_NOT_SUPPORTED`.
- Dependencies/integration: executor field access ultimately reaches these handlers through region dispatch; they in turn depend on OS mapping and low-level I/O/PCI hooks (`acpi_os_map_memory`, `acpi_hw_read_port`, `acpi_os_read_pci_configuration`).
- Risks/study notes: system-memory access does manual mapping reuse and page-limited map sizing, so stale mapping management lives outside this file. Several handlers are stubs returning `AE_OK` (`CMOS`, `PCI BAR`), which is notable when reviewing platform coverage.
