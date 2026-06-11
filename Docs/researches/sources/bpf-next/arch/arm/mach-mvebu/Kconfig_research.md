# Research: sources/bpf-next/arch/arm/mach-mvebu/Kconfig

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/Kconfig`
- Declares the Marvell EBU family split across Armada 370/375/38x/39x/XP, Dove, and Kirkwood, with a common v7 bucket that selects SMP, suspend, coherency, clocks, IRQ, and cache support as needed.
- Study note: Kconfig carries many architecture-level contracts, especially which platforms use coherency fabric, SCU, TWD, or Orion legacy blocks.
