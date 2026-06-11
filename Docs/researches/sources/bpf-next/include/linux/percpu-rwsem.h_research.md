# Research: sources/bpf-next/include/linux/percpu-rwsem.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/percpu-rwsem.h`
- Read-mostly semaphore implementation using per-CPU reader counters and RCU synchronization.
- Important symbols are `struct percpu_rw_semaphore`, the DEFINE macros, reader APIs (`percpu_down_read*`, `percpu_up_read()`), writer prototypes, and the cleanup/guard helpers.
- Dependencies include `linux/percpu.h`, `rcuwait`, `rcu_sync`, wait queues, lockdep, and cleanup helpers.
- Integration role: allows extremely cheap reader entry/exit when the semaphore is in its fast path, while writers coordinate by blocking new readers and draining per-CPU counts.
- Risks and study notes: correctness depends on the documented preemption-disable critical sections and memory barriers. The write-side implementation is elsewhere, so this header mainly defines the contract readers must obey.
