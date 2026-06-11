# Research: sources/bpf-next/arch/alpha/kernel/core_cia.c

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/kernel/core_cia.c`
- Purpose: implements CIA/PYXIS chipset support: PCI config-space access, DMA/IOMMU window setup, TBIA workarounds, SRM state preservation, arch init, PCI init, and machine-check decoding.
- Dependencies/integration/risk/study notes: built around `asm/core_cia.h`, Alpha machine-check state (`mcheck_expected/taken`), `alpha_mv`, `pci_isa_hose`, memblock, and custom `cia_ioremap` helpers. This is highly hardware-sensitive code: non-reentrant config cycles, explicit `mb()/draina()` sequencing, broken-TBIA probes/workarounds, and revision-specific DAC/window logic are all fragile but central to Alpha PCI/DMA bring-up.
