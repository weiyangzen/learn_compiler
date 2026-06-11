# Research: sources/bpf-next/arch/s390/mm/pfault.c

Source group: `group-000874-26baff038071`
Grouped report: `Docs/researches/groups/group-000874-26baff038071_research.md`

## `sources/bpf-next/arch/s390/mm/pfault.c`
- Purpose: s390 guest “pseudo page fault” handling that lets a VM guest block a faulting userspace task instead of stalling the whole virtual CPU while the host pages data in.
- Important symbols: boot option `nopfault`; diagnose setup/teardown via `__pfault_init()` / `__pfault_fini()`; interrupt handler `pfault_interrupt()`; cleanup path `pfault_cpu_dead()`; init hook `pfault_irq_init()`.
- Dependencies/config: external interrupt registration, diagnose `0x258`, task lookup by pid token, per-task `thread.pfault_wait`, CPU hotplug.
- Integration role: virtualization performance feature integrated into scheduler/task wakeup behavior.
- Risks: correctness depends on ordering between initial and completion interrupts across CPUs; `pfault_wait` values `-1/0/1` encode that race resolution. Reference management is delicate because tasks can be woken on different CPUs.
- Study notes: the handler never sleeps directly; it sets `TASK_UNINTERRUPTIBLE` and `need_resched`, relying on return-to-userspace scheduling.
