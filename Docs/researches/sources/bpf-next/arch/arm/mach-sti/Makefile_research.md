# Research: sources/bpf-next/arch/arm/mach-sti/Makefile

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-sti/Makefile`
- Purpose: build wiring for STi ARM machine support.
- Important symbols/config: always builds `board-dt.o` under `CONFIG_ARCH_STI`; builds `platsmp.o` only with `CONFIG_SMP`.
- Dependencies/integration: this file is the only link-time path to STi DT registration and SMP hooks.
- Risks/study notes: no per-SoC object split here, so DT match tables drive runtime differentiation.
