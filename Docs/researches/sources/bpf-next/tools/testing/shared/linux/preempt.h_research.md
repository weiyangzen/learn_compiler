# Research: sources/bpf-next/tools/testing/shared/linux/preempt.h

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/shared/linux/preempt.h`
Purpose: stub preemption API for shared tests. Important symbols: external `preempt_count`, macros `preempt_disable/enable` using `uatomic_inc/dec`, `in_interrupt()` always false. Dependencies/integration: enough for imported code paths that assert preemption nesting. Risks/study notes: it tracks a counter but does not change scheduling or CPU affinity semantics.
