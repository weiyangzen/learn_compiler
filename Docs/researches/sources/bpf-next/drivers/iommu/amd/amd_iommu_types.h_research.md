# Research: sources/bpf-next/drivers/iommu/amd/amd_iommu_types.h

Source group: `group-002045-fa7e24f9b43d`
Grouped report: `Docs/researches/groups/group-002045-fa7e24f9b43d_research.md`

## `sources/bpf-next/drivers/iommu/amd/amd_iommu_types.h`
- Purpose: AMD IOMMU type and register-definition hub. It defines MMIO offsets, bitfields, hardware feature masks, core driver structs, iteration macros, and interrupt-remapping formats.
- Important symbols/configuration: extensive register/feature macros such as `MMIO_*`, `FEATURE_*`, `CONTROL_*`, `DTE_*`, `CMD_*`; key structs include `amd_iommu`, `amd_iommu_pci_seg`, `protection_domain`, `nested_domain`, `iommu_dev_data`, `dev_table_entry`, `irq_remap_table`, `amd_ir_data`; iteration helpers like `for_each_iommu` and `for_each_pci_segment`; guest interrupt modes in `enum amd_iommu_intr_mode_type`.
- Dependencies: pulls in PCI, MSI, IOMMUFD, generic pagetable headers, and many kernel primitives.
- Integration role: establishes the data model shared across all AMD source files and encodes the hardware ABI the driver programs.
- Risks: hardware bitfield definitions are security-critical. A wrong constant here would corrupt DTEs, logs, command buffers, or interrupt remapping globally. Some structs intentionally overlay multiple domain implementations through unions, so misuse can be subtle.
- Study notes: this file is the reference map for the rest of the AMD driver. When reading implementation code, resolve every magic field access back here.
