# Research: sources/bpf-next/arch/x86/realmode/rm/stack.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/rm/stack.S`
Purpose: reserves shared heap and stack storage for the realmode environment. Important symbols: `HEAP`, `heap_end`, `rm_heap`, `rm_stack`, `rm_stack_end`. Integration role: consumed by trampoline and wakeup code for temporary workspace before normal kernel stacks exist. Risks/study notes: sizes are fixed at 2 KiB each, so deep call chains or added state here are sensitive.
