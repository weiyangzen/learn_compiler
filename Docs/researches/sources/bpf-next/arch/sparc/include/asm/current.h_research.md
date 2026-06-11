# Research: sources/bpf-next/arch/sparc/include/asm/current.h

Source group: `group-000884-e77c5d23eca4`
Grouped report: `Docs/researches/groups/group-000884-e77c5d23eca4_research.md`

## `sources/bpf-next/arch/sparc/include/asm/current.h`
Purpose: current-task accessor definition. Important symbols: SPARC64 global register binding `register struct task_struct *current asm("g4")`; SPARC32 inline `__get_current()` from `current_thread_info()->task`. Dependencies: thread-info layout and SPARC64 register convention. Integration role: fast `current` access across kernel code. Risks/study notes: SPARC64 assumes `%g4` convention globally; assembly/C must preserve it.
