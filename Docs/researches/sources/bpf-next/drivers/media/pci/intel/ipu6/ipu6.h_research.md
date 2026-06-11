# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6.h

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6.h`
- Purpose: central IPU6 shared header for device identity, firmware names, hardware-version helpers, MMU hardware descriptors, and ISYS/PSYS platform-data structs.
- Key symbols/config: `enum ipu6_version` plus `is_ipu6*()` helpers gate many generation-specific branches; `struct ipu6_mmu_hw` describes hardware stream cache partitioning and ZLW settings; `struct ipu6_isys_internal_pdata` carries per-platform limits such as stream counts, SRAM geometry, IRQ registers, and enhanced-IWAKE flags.
- Dependencies/integration/risks: this is the schema connecting PCI probe-time detection to child-driver behavior; comments around MMU trash/ZLW behavior explain important hardware assumptions not obvious from code alone; header-level limits and block sizes must stay synchronized with firmware expectations.
