# Research: sources/bpf-next/include/linux/rcutree.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/rcutree.h`
Purpose: public interface for hierarchical/tree-based RCU implementations on larger systems. It declares scheduler, expedited GP, polling, hotplug, and boot-state entry points.

Important symbols/config: `struct rcu_gp_oldstate` tracks normal and expedited GP tokens (`rgos_norm`, `rgos_exp`), and `same_state_synchronize_rcu_full()` compares both. `CONFIG_PROVE_RCU` gates `rcu_irq_exit_check_preempt()`, and `CONFIG_HOTPLUG_CPU` controls whether some CPU callbacks are real functions or `NULL` macros.

Dependencies/integration: coupled to scheduler context-switch paths, CPU hotplug, boot lifecycle, and RCU polling APIs used by generic wait helpers. This is the “full” counterpart to `rcutiny.h`; common code must tolerate both headers presenting the same logical API with different implementation costs.

Study notes: this header is declaration-heavy; useful follow-up is mapping each symbol to its call sites in scheduler/hotplug code.
