# Research: sources/bpf-next/include/linux/rwlock_api_smp.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rwlock_api_smp.h`
Purpose: SMP/debug implementation glue for rwlock raw APIs, including prototypes, optional inlining redirection, and preemption/irq/lockdep wrappers. Important symbols: `_raw_read_lock`/`_raw_write_lock` families, `__raw_*` inline implementations, and `_raw_write_trylock_irqsave`.
Dependencies/integration: sits between high-level rwlock macros and low-level arch `do_raw_*` primitives, with lockdep and preemption management. Risks/study notes: lock-acquire/release side effects explicitly manipulate preemption and interrupt state, so pairing rules are strict.
