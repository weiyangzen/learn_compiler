# Research: sources/bpf-next/arch/powerpc/include/asm/tce.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/tce.h`
Purpose: supplies minimal TCE/IOMMU constants for PowerPC DMA translation entries, including bus type (`TCE_VB`, `TCE_PCI`) and permission bits. Dependencies/integration: kernel-only, layered on `<asm/iommu.h>`; risk/study note: comment distinguishes virtual-bus vs PCI format and HW/SW coherency, but only flag values are present here, so semantics live elsewhere.
