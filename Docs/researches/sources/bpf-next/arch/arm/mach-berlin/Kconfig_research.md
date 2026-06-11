# Research: sources/bpf-next/arch/arm/mach-berlin/Kconfig

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-berlin/Kconfig`
- Purpose and role: Marvell Berlin architecture menu.
- Key symbols/config: `ARCH_BERLIN` plus SoC variants `MACH_BERLIN_BG2`, `BG2CD`, `BG2Q`; selects IRQ, timer, pinctrl, reset, and L2/SCU features per variant.
- Dependencies, risks, study notes: SMP capability and cache controller choice vary by sub-SoC.
