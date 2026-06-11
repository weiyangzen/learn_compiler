# Research: sources/bpf-next/include/linux/acpi_iort.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/acpi_iort.h`
- Purpose: ACPI IORT helpers for MSI, IRQ-domain, and IOMMU topology translation.
- Important symbols/configuration: IRQ extraction macros `IORT_IRQ_MASK()` / `IORT_IRQ_TRIGGER_MASK()`; PMCG model IDs; token registration/find APIs; under `CONFIG_ACPI_IORT`, helpers map MSI IDs, translate ITS physical addresses, fetch device IRQ domains, PMSI info, reserved regions, DMA ranges, and IOMMU IDs.
- Dependencies/integration: depends on ACPI, fwnodes, IRQ domains, and generic device/IOMMU plumbing.
- Risks: feature-off stubs often fall back to identity mapping for MSI IDs but `-ENODEV`/`NULL` for other services, so callers must not assume a single failure mode.
- Study notes: the token registration API is always available, while actual IORT parsing/translation is conditional.
