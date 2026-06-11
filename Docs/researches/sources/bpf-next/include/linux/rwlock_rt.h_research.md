# Research: sources/bpf-next/include/linux/rwlock_rt.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rwlock_rt.h`
Purpose: PREEMPT_RT rwlock API mapping traditional rwlock calls onto RT reader/writer primitives. Important symbols: `rwlock_init`, `rt_read_lock`/`rt_write_lock` declarations, and inline `read_lock`/`write_lock`/unlock wrappers plus `write_trylock_irqsave`.
Dependencies/integration: used when `CONFIG_PREEMPT_RT` replaces raw rwlock semantics with sleepable RT-aware behavior. Risks/study notes: irqsave flags become dummy `0`; callers expecting classic hard-IRQ-disabling semantics need to understand this semantic shift.
