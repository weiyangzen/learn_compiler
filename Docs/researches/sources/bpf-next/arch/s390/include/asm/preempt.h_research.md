# Research: sources/bpf-next/arch/s390/include/asm/preempt.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/preempt.h`
s390 preemption count implementation stored in lowcore. It folds `NEED_RESCHED` into the MSB (`PREEMPT_NEED_RESCHED`) so decrement-to-zero indicates both preemptible and resched-needed, provides lowcore-aware `preempt_count()`, atomic add/sub/set helpers, flag manipulation, and `should_resched()` against a target offset. Integration is with lowcore, atomic ops, `MFEATURE_LOWCORE`, and dynamic preemption hooks; risk is the inverted-resched-bit design, which is efficient but easy to misread when debugging counts.
