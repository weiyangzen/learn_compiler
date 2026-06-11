# Research: sources/bpf-next/drivers/acpi/riscv/rimt.c

Source group: `group-001035-a7bb044cdb0c`
Grouped report: `Docs/researches/groups/group-001035-a7bb044cdb0c_research.md`

## `sources/bpf-next/drivers/acpi/riscv/rimt.c`
- Purpose: parses the RISC-V IOMMU Mapping Table (RIMT), registers IOMMU firmware nodes, and translates PCI/platform devices to IOMMU fwspec data.
- Important symbols/configuration: `rimt_iommu_register()` records the fwnode associated with a discovered IOMMU node; `rimt_iommu_configure_id()` maps devices to IOMMUs; `riscv_acpi_rimt_init()` caches the table when `CONFIG_ACPI_RIMT` is enabled.
- Dependencies: ACPI RIMT structures, IOMMU core (`acpi_iommu_fwspec_init`), PCI/platform device APIs, static fwnodes, and device links.
- Integration role: arch-specific ACPI-to-IOMMU translation layer for RISC-V, analogous to IORT-style plumbing on other architectures.
- Risks: the global `rimt_fwnode_list` has no visible unregister path, so removed IOMMU devices could leave stale mappings; ID and node translation mostly trust firmware-provided offsets into `rimt_table`, with only selective overflow/null checks.
- Study notes: platform-device matching can key off ACPI full pathname strings, PCI root-complex matching is segment-based, and PCI ATS support is propagated into `iommu_fwspec` flags when the RIMT root-complex node advertises it.
