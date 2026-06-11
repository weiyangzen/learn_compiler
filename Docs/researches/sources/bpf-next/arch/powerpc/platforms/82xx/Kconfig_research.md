# Research: sources/bpf-next/arch/powerpc/platforms/82xx/Kconfig

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/82xx/Kconfig`
Purpose: Kconfig menu for PowerQUICC II / 82xx boards. Important configuration: `PPC_82xx` selects `FSL_SOC`; board options `EP8248E` and `MGCOGE` both select `CPM2`, optional indirect PCI, and board-specific networking helpers. Integration role: gates inclusion of common PQ2 code plus specific board files. Study note: PCI support is board-driven and conditional even though the platform menu itself does not select `HAVE_PCI`.
