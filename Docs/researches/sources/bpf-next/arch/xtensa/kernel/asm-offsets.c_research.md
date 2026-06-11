# Research: sources/bpf-next/arch/xtensa/kernel/asm-offsets.c

Source group: `group-000957-c4f1b662165f`
Grouped report: `Docs/researches/groups/group-000957-c4f1b662165f_research.md`

## `sources/bpf-next/arch/xtensa/kernel/asm-offsets.c`
Purpose: emits C-offsetof constants for assembly. Key symbols: `PT_*`, `TASK_*`, `THREAD_*`, `EXC_TABLE_*`, debug/hibernation offsets. Integration role: keeps assembly and C structure layouts synchronized. Risks/study notes: typo `TI_STSTUS` exists in emitted name; consumers must match the emitted symbol, not the intended spelling.
