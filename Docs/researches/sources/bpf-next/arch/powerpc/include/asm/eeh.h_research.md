# Research: sources/bpf-next/arch/powerpc/include/asm/eeh.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/eeh.h`
Purpose: main powerpc EEH (Enhanced Error Handling) subsystem contract for PCI error isolation, PE/device tracking, recovery operations, and MMIO wrappers. It defines the core data structures and platform ops.
Key symbols/config: flags for subsystem/PE/device state, `struct eeh_pe`, `struct eeh_dev`, `struct eeh_ops`, traversal helpers, recovery APIs, `EEH_POSSIBLE_ERROR`, and PPC64 MMIO wrappers like `eeh_readl()`. Heavy dependencies include PCI, PHB, iommu, and platform-specific backends.
Integration/risk/study: This is a large state machine surface. The PE hierarchy, recovery/reset states, and all-ones MMIO error detection are the most important study areas.
