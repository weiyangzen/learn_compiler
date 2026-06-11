# Research: sources/bpf-next/arch/xtensa/include/asm/mmu.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/mmu.h`
Purpose: mmu context type definition.
Key pieces: noMMU includes generic stub; MMU case defines `mm_context_t` with per-CPU ASIDs and last CPU.
Integration/risk/study: small but directly consumed by `mmu_context.h`.
