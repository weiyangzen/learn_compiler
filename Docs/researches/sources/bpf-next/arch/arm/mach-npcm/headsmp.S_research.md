# Research: sources/bpf-next/arch/arm/mach-npcm/headsmp.S

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-npcm/headsmp.S`
Purpose: secondary CPU entry for NPCM7xx. Important symbols: `npcm7xx_secondary_startup`, `safe_svcmode_maskall r0`, `secondary_startup`. Dependencies: generic ARM SMP entry helpers. Integration role: fixes boot ROM behavior by forcing SVC mode with interrupts masked before jumping into the normal secondary startup path. Risks/study notes: very small but critical ABI surface; assumes Boot ROM already brought the CPU to a usable enough execution state.
