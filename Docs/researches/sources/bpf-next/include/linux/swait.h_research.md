# Research: sources/bpf-next/include/linux/swait.h

Source group: `group-003817-2272506a7e30`
Grouped report: `Docs/researches/groups/group-003817-2272506a7e30_research.md`

## `sources/bpf-next/include/linux/swait.h`
- Purpose: declares “simple waitqueues,” a reduced-feature wait primitive optimized for deterministic bounded wakeup/lock behavior, especially for RT-sensitive paths.
- Important symbols/config: `swait_queue_head`, `swait_queue`, init macros, wake APIs, and wait-event macros such as `swait_event_*_exclusive`. Comments document deliberate feature removals vs regular waitqueues: only exclusive wakeups, uniform task-state wake rules, no custom wake callbacks.
- Dependencies/integration: depends on list/spinlock/wait/current infrastructure. Used by low-latency kernel paths that cannot tolerate regular waitqueue complexity.
- Risks/study notes: lockless waiter checks (`swait_active()`, `swq_has_sleeper()`) require strict memory-ordering discipline; the header explicitly warns about missed wakeups. Because all sleeps are exclusive and simpler, code ported from regular waitqueues may lose semantics if assumptions about mixed states or wake-all-from-IRQ still exist.
