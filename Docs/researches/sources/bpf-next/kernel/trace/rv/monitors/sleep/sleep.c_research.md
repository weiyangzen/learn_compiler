# Research: sources/bpf-next/kernel/trace/rv/monitors/sleep/sleep.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/sleep/sleep.c`
Purpose/integration: rich per-task LTL monitor for undesirable RT sleeps, waking provenance, and allowed exceptions; child of `rv_rtapp`.  
Symbols/config/deps: `ltl_atoms_fetch()` marks RT/PI-boosted tasks; `ltl_atoms_init()` initializes many policy atoms, with special handling for kernel threads, migration threads, and RCU threads. Trace handlers pulse/update atoms for `sched_set_state`, wake/waking provenance, RT-mutex contention, selected syscalls (`clock_nanosleep`, `futex`, `epoll_wait`), syscall exit cleanup, and `sched_kthread_stop`.  
Risks/study notes: logic spans syscall decoding, IRQ/NMI/task context sampling, and long-lived atom updates; the `FIXME` on `handle_kthread_stop()` acknowledges a race with other tracepoint handlers; this file is the best place to study monitor semantics because the generated Buchi automaton alone is hard to interpret.
