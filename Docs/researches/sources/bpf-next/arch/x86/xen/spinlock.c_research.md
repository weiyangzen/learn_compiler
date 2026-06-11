# Research: sources/bpf-next/arch/x86/xen/spinlock.c

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/x86/xen/spinlock.c`
Purpose: Xen PV queued-spinlock backend, using per-CPU Xen IPIs to wake blocked waiters instead of pure spinning.
Key pieces: per-CPU `lock_kicker_irq`, `irq_name`, `xen_qlock_wait_nest`; wait path `xen_qlock_wait()` polls a disabled IRQ; kick path `xen_qlock_kick()` sends `XEN_SPIN_UNLOCK_VECTOR`; `xen_init_spinlocks()` patches `pv_ops_lock`.
Integration/risk/study: depends on paravirt qspinlock hooks and Xen event IRQs; correctness depends on no-delivery semantics for the bound-but-disabled IRQ, NMI avoidance, and early/partial CPU initialization.
