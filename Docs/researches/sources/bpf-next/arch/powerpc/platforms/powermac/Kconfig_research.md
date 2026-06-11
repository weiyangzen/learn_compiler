# Research: sources/bpf-next/arch/powerpc/platforms/powermac/Kconfig

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/Kconfig`
Purpose: PowerMac platform Kconfig and related sub-options.

Important symbols/configuration: `CONFIG_PPC_PMAC` selects ADB/CUDA reset, MPIC, forced PCI, indirect PCI or U3 DART depending on width, hash MMU, and zone DMA; `CONFIG_PPC_PMAC64` adds MPIC U3 HT IRQs and 970 nap; `CONFIG_PPC_PMAC32_PSURGE` enables powersurge SMP upgrade-card support.

Dependencies: Kconfig only.

Integration role: governs major architectural split between 32-bit/64-bit PowerMac support and optional upgrade-card SMP code.

Risks: defaults `y`, so PowerMac support is broadly included on matching architectures.

Study notes: selected symbols forecast heavy reliance on MPIC and legacy Apple buses in later files.
