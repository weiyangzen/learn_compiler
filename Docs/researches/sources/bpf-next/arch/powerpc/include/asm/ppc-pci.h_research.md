# Research: sources/bpf-next/arch/powerpc/include/asm/ppc-pci.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/ppc-pci.h`
Purpose: common PowerPC PCI arch declarations, especially PHB/device-tree/RTAS/EEH integration.

Important symbols/configuration: available only with `CONFIG_PCI`; exports global PHB/device handles, BUID helpers, device-node traversal, RTAS config-space accessors, IOMMU registration hooks, and EEH helper prototypes under `CONFIG_EEH`.

Dependencies: Linux PCI plus `asm/pci-bridge.h`; optional ties to RTAS, IOMMU API, EEH, and FSL ULI support.

Integration role: central header joining generic PCI enumeration with PowerPC-specific firmware, PHB, and error-recovery infrastructure.

Risks: no-op stubs appear for some disabled configurations, so behavior can collapse silently outside matching config sets; consumers of EEH APIs must guard on `CONFIG_EEH`.

Study notes: `PCI_BUSNO(bdfn)` is a simple extractor macro, while more complex PHB/firmware interactions stay out-of-line.
