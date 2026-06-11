# Research: sources/bpf-next/arch/arm64/kernel/pi/relocate.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/pi/relocate.c`
Purpose: runtime relocation applier for the PI kernel image. Important symbols: `rela_start/end`, `relr_start/end`, and `relocate_kernel(u64 offset)`. Dependencies: `linux/elf.h`, `CONFIG_RELR`, and `pi.h`. Integration: first applies plain `R_AARCH64_RELATIVE` relocations, then optional compressed RELR relocations once the relocation offset is known. Risks/study notes: RELR decoding assumes aligned even address entries and falls back to RELA for odd/special cases; if `offset==0`, RELR work is skipped deliberately.
