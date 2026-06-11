# Research: sources/bpf-next/arch/arm/mach-dove/Kconfig

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-dove/Kconfig`
- Purpose and role: Marvell Dove architecture menu, including legacy board support.
- Key symbols/config: `ARCH_DOVE`, `DOVE_LEGACY`, and `MACH_CM_A510`; selects MVEBU MBUS, Orion legacy platform support, pinctrl, PM domains, and optional PCI quirks.
- Dependencies, risks, study notes: visible code mixes DT-ish SoC code with legacy machine files like `cm-a510.c`.
