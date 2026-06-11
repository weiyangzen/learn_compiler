# Research: sources/bpf-next/arch/m68k/include/asm/mac_baboon.h

Source group: `group-000760-5e17a3562d65`
Grouped report: `Docs/researches/groups/group-000760-5e17a3562d65_research.md`

## `sources/bpf-next/arch/m68k/include/asm/mac_baboon.h`
Purpose: describes the PowerBook 190 “Baboon” custom IC relevant to media-bay and IDE-adjacent interrupt handling. Important symbols are `BABOON_BASE`, `struct baboon`, `baboon_present`, and the interrupt registration/enable/disable declarations. Integration role is a typed MMIO view and controller API for one machine-specific chip. Risk/study note: comments mark several status bits as unknown, so this interface is partly reverse-engineered.
