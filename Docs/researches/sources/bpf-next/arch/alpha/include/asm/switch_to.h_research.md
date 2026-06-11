# Research: sources/bpf-next/arch/alpha/include/asm/switch_to.h

Source group: `group-000676-2331da7669bb`
Grouped report: `Docs/researches/groups/group-000676-2331da7669bb_research.md`

## `sources/bpf-next/arch/alpha/include/asm/switch_to.h`
Purpose: task-switch macro wrapper. Key symbols: `alpha_switch_to()`, `switch_to(P,N,L)`. Depends on `virt_to_phys(&task_thread_info(N)->pcb)` and `check_mmu_context()`. Role: integrates low-level context switch with MMU ASN maintenance. Risks/study: PCB physical address is passed directly to assembly switch code.
