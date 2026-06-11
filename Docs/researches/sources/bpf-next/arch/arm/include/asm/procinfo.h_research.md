# Research: sources/bpf-next/arch/arm/include/asm/procinfo.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/procinfo.h`
Purpose: describes CPU identification records emitted by assembly for boot-time processor selection. Key symbols/config: `struct proc_info_list` with CPUID masks, MMU flags, cache flush hook, names, hwcaps, and vtables. Dependencies/integration: populated by `arch/arm/mm/proc-*.S` and read during early boot. Risks/study notes: comment stresses the layout is defined by assembly, not C; treat it as a fixed binary contract.
