# Research: sources/bpf-next/arch/arm/mach-ep93xx/Kconfig

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-ep93xx/Kconfig`
- Purpose and role: EP93xx architecture menu with several legacy board selections.
- Key symbols/config: `ARCH_EP93XX`, required ARM920T/VIC/common clock options, and boards like `MACH_TS72XX`, `MACH_EDB93XX`, `MACH_VISION_EP9307`.
- Dependencies, risks, study notes: visible subset contains only configuration, but it shows strong legacy-boot dependence (`ATAGS`, appended DTB compatibility).
