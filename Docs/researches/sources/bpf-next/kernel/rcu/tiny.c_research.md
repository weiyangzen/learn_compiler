# Research: sources/bpf-next/kernel/rcu/tiny.c

Source group: `group-003928-f3c425513a98`
Grouped report: `Docs/researches/groups/group-003928-f3c425513a98_research.md`

## `sources/bpf-next/kernel/rcu/tiny.c`
Implements Tiny RCU for minimal/UP-style configurations: a single global callback list, trivial grace-period progression, and polling helpers. It is the stripped-down alternative to Tree RCU and assumes quiescent states are easy to detect on a uniprocessor-style system.

Important symbols and configuration:
- Global state is `struct rcu_ctrlblk rcu_ctrlblk` with one callback list and `gp_seq`.
- `rcu_qs()` marks a quiescent state, advances `gp_seq`, and promotes queued callbacks to “done” by moving `donetail`.
- `rcu_sched_clock_irq()` reports quiescent states from timer interrupts or forces rescheduling if callbacks are pending.
- `call_rcu()` appends to the single callback list and nudges CPU 0 if the current task is idle.
- `rcu_process_callbacks()` is the `RCU_SOFTIRQ` handler body registered in `rcu_init()`.
- `synchronize_rcu()` is trivial here: because a legal caller cannot already be in an RCU read-side critical section, it just bumps `gp_seq` under preemption disable.
- Polling/barrier helpers: `rcu_barrier()`, `get_state_synchronize_rcu()`, `start_poll_synchronize_rcu()`, `poll_state_synchronize_rcu()`, and torture-only GP formatting helpers.

Dependencies and integration:
- Depends on core interrupt/softirq infrastructure, `rcupdate_wait.h`, and common RCU debug/trace hooks from `rcu.h`.
- Initializes Tiny RCU in `rcu_init()` by opening `RCU_SOFTIRQ`, running early boot tests, and calling `tasks_cblist_init_generic()` for Tasks RCU callback setup.
- Uses `call_rcu_hurry` in `rcu_barrier()` through `wait_rcu_gp()`.

Risks and study notes:
- This implementation is intentionally minimal; correctness assumptions depend on the Tiny RCU environment rather than sophisticated tree logic.
- The callback list manipulation in `rcu_process_callbacks()` is IRQ-protected, not lock-based. Any attempt to reuse Tree RCU assumptions here would be misleading.
- `synchronize_rcu()` doing almost nothing is a feature, not an omission: on this configuration, the caller’s context and UP semantics provide the guarantee.
- Good file to study first for the high-level RCU lifecycle before reading `srcutree.c`.
