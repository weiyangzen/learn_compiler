# Research: sources/bpf-next/kernel/context_tracking.c

Source group: `group-003910-b2319dd44c5a`
Grouped report: `Docs/researches/groups/group-003910-b2319dd44c5a_research.md`

## `sources/bpf-next/kernel/context_tracking.c`
Purpose: per-CPU context-tracking state machine for RCU, idle, user/guest, IRQ, and NMI transitions. It lets RCU treat idle/userspace/guest execution as extended quiescent states.

Important symbols/configuration:
- `DEFINE_PER_CPU(struct context_tracking, context_tracking)` is the core state.
- `CONFIG_CONTEXT_TRACKING_IDLE` enables `ct_idle_enter/exit`, `ct_irq_enter/exit`, `ct_nmi_enter/exit`, and the `ct_kernel_enter/exit[_state]` EQS transitions.
- `CONFIG_CONTEXT_TRACKING_USER` adds `__ct_user_enter/__ct_user_exit`, `context_tracking_key`, recursion tracking, tracepoints, and CPU activation via `ct_cpu_track_user()`.

Dependencies/integration:
- Heavy coupling to RCU (`rcu_is_watching_curr_cpu`, `rcu_task_enter/exit`, deferred QS helpers), IRQ/NMI state, tracing, and vtime accounting.
- Exported entry points are intended for low-level arch entry/exit and idle code.

Risks:
- Call ordering is fragile: many paths require IRQs disabled and `noinstr` discipline.
- Nesting fields (`nesting`, `nmi_nesting`, recursion) are manually maintained; imbalance can silently corrupt RCU state.
- Obsolete wrappers (`ct_user_enter/exit`, `*_callable`) explicitly document unsafe tracing/lockdep interactions.

Study notes:
- Follow the transition pairs: `ct_kernel_exit_state()` clears RCU watching, `ct_kernel_enter_state()` restores it.
- The `ct->active` fast path distinction is important: some CPUs track state without full RCU/vtime work.
