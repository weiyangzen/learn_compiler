# Research: sources/bpf-next/arch/powerpc/platforms/pasemi/pasemi.h

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pasemi/pasemi.h`
Purpose: internal declarations for PA Semi platform files.

Important symbols/configuration: boot-time helpers, PCI config address mapper, register mapping init, power-saving asm entries, optional astate helpers, and exported `pasemi_pci_controller_ops`.

Dependencies: shared by most PA Semi source files.

Integration role: local contract header stitching together setup, PCI, idle, time, and IOMMU code.

Risks: none directly.

Study notes: the conditional `check_astate/restore_astate` stubs explain why idle code can compile without cpufreq support.
