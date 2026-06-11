# Research: sources/bpf-next/arch/openrisc/include/asm/tlb.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/tlb.h`
- Purpose: declares OpenRISC uses generic TLB gather helpers, with comment documenting lack of efficient range flush.
- Important symbols: no arch code beyond includes.
- Dependencies/integration: pulls in `asm-generic/tlb.h`.
- Risks/study notes: comment explains policy: range flushes collapse to mm flushes elsewhere.
