# Research: sources/bpf-next/drivers/vfio/pci/ism/Kconfig

Source group: `group-003469-799967d488da`
Grouped report: `Docs/researches/groups/group-003469-799967d488da_research.md`

## `sources/bpf-next/drivers/vfio/pci/ism/Kconfig`
- Purpose: config gate for VFIO support for IBM ISM PCI devices on s390.
- Important symbols/config: `ISM_VFIO_PCI`, depends on `S390`, selects `VFIO_PCI_CORE`.
- Dependencies/integration: enables the ISM-specific VFIO PCI variant.
- Risks: arch-specific by design.
- Study notes: this variant exists because ISM devices need nonstandard zPCI access behavior.
