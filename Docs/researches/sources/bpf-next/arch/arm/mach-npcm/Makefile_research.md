# Research: sources/bpf-next/arch/arm/mach-npcm/Makefile

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-npcm/Makefile`
Purpose: build wiring for NPCM. Important symbols: per-SoC object selection plus `platsmp.o headsmp.o` when `CONFIG_SMP`. Integration role: ties SMP support only to configurations that need it. Risks/study notes: both SMP files are generic to NPCM7xx even though the Makefile key is only `CONFIG_SMP`.
