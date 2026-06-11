# Research: sources/bpf-next/lib/test_lockup.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_lockup.c`
- Purpose: parameterized module that deliberately creates lockups, sleeps under selected states, disables IRQ/preemption/softirq, grabs various locks, allocates pages, and can fan work out to all CPUs to exercise watchdogs and stall detectors.
- Important symbols: many module params (`time_*`, `cooldown_*`, `iterations`, `all_cpus`, `state`, `disable_irq`, `lock_*`, file-lock options, allocation options); runtime helpers `test_lock()`, `test_unlock()`, `test_wait()`, `test_lockup()`, `test_work_fn()`, validation helpers `test_kernel_ptr()` and `test_magic()`.
- Dependencies/config: scheduling, watchdog touch helpers, lock primitives, file/inode/sb internals, workqueues, page allocator, optional debug magic checks under `CONFIG_DEBUG_SPINLOCK` and `CONFIG_PREEMPT_RT`.
- Integration role: operator/selftest tool for provoking soft lockups, hard lockups, RCU stalls, lock contention, and lock-wait measurements under tightly controlled conditions.
- Risks/study notes: intentionally dangerous module. It refuses some sleep-in-atomic combinations, but many parameters can still deadlock or stall the system. The return value `-EAGAIN` on “successful” completion is deliberate so the module does not remain loaded.
