# Research: sources/bpf-next/arch/arm/mach-mmp/Kconfig

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-mmp/Kconfig`
- Declares the Marvell MMP family and DT-capable subtargets for ARMv5 MMP, ARMv7 MMP2, and ARMv7 MMP3, along with CPU-specific selectors.
- Study note: timer, pinctrl, reset-controller, cache, and PM-domain selections differ by generation, so Kconfig carries a large part of the architecture split.
