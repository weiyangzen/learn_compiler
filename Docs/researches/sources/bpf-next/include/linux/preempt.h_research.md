# Research: sources/bpf-next/include/linux/preempt.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/preempt.h`
Central header for preemption-count layout, execution-context predicates, preempt enable/disable primitives, guards, preempt notifiers, and preemption-model queries. Important content includes the bit allocations for preempt/softirq/hardirq/NMI state, `in_*()` macros, `preempt_disable()/enable()`, nested-preemption helpers for PREEMPT_RT, notifier interfaces, and model detection (`preempt_model_*`). It integrates deeply with scheduler, interrupt, lockdep, and RT behavior; the biggest study risks are config-dependent semantics (`CONFIG_PREEMPT_COUNT`, `CONFIG_PREEMPTION`, `CONFIG_PREEMPT_RT`, `CONFIG_PREEMPT_DYNAMIC`) and using context-detection macros like `in_atomic()` too casually outside their documented limits.
