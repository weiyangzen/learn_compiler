# Research: sources/bpf-next/arch/arm64/kernel/acpi.c

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/kernel/acpi.c`
Purpose: arm64 ACPI bootstrap, firmware table mapping, ACPI-vs-DT selection, EFI-backed ACPI memory attribute handling, APEI SEA claiming, and a few CPU/UID helpers.

Important symbols/configuration: `parse_acpi()` early param handling (`off/on/force/nospcr`), `dt_is_stub()`, `acpi_boot_table_init()`, `acpi_fadt_sanity_check()`, `acpi_psci_present()/use_hvc()`, `acpi_os_ioremap()`, `apei_claim_sea()`, `arch_reserve_mem_area()`, `acpi_get_cpu_uid()` and `get_cpu_for_acpi_id()`.

Dependencies/integration: couples ACPI core, FADT/MADT/SPCR/BGRT/FACS parsing, EFI memmap attributes, memblock, suspend signature capture, GHES/APEI, and arm64 DAIF/NMI semantics.

Risks/study notes: several security/correctness checks prevent AML or ACPI overrides from remapping kernel memory improperly. `acpi_os_ioremap()` carefully distinguishes EFI memory classes and rejects multi-region spans. Boot-time ACPI enablement depends on both command line and whether the DT is only a stub.
