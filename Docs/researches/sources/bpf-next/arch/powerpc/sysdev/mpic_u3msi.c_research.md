# Research: sources/bpf-next/arch/powerpc/sysdev/mpic_u3msi.c

Source group: `group-000853-d2817b39254f`
Grouped report: `Docs/researches/groups/group-000853-d2817b39254f_research.md`

## `sources/bpf-next/arch/powerpc/sysdev/mpic_u3msi.c`
- Purpose: legacy U3/U4 MSI setup that programs bridge-specific “magic” addresses and maps MSI vectors onto MPIC hardware IRQs.
- Key symbols/config: `find_ht_magic_addr()`, `find_u4_magic_addr()`, setup/teardown hooks installed into each `pci_controller`, custom `mpic_u3msi_chip`, and global `msi_mpic`.
- Dependencies/integration/risks: depends on `msi_bitmap`, PCI capability walking, host-bridge compatibility checks, and MPIC IRQ mapping; code explicitly says MSI-X is untested, uses a global singleton MPIC, and relies on hardware-specific address encoding tricks.
