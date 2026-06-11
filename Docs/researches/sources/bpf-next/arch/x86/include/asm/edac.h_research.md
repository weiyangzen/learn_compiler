# Research: sources/bpf-next/arch/x86/include/asm/edac.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/edac.h`
- Purpose: EDAC helper for atomic scrub of memory.
- Important symbols: `edac_atomic_scrub()`.
- Dependencies/integration: uses `lock addl $0, mem` loop to force safe read-modify-write on 32-bit words.
- Risks/study notes: the comment states SMP/DMA/interrupt safety intent; size is handled in 4-byte units only.
