# Research: sources/bpf-next/arch/arm/include/asm/switch_to.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/switch_to.h`
Purpose: wraps low-level task context switch with ARM-specific pre/post requirements. Key symbols/config: `__complete_pending_tlbi()` on preemptible SMP v7, `__switch_to()`, and `switch_to(prev,next,last)` updating `__entry_task` when needed. Dependencies/integration: scheduler context-switch path; depends on TLB semantics and percpu entry-task state. Risks/study notes: the TLB completion barrier before migration is the main subtlety.
