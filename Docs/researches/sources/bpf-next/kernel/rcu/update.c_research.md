# Research: sources/bpf-next/kernel/rcu/update.c

Source group: `group-003930-241651623231`
Grouped report: `Docs/researches/groups/group-003930-241651623231_research.md`

## `sources/bpf-next/kernel/rcu/update.c`
- Purpose: Holds generic RCU update-side support shared across RCU flavors: mode toggles, boot/runtime transition helpers, lockdep-visible read-lock state queries, synchronous-wait helpers, debug-object support for `rcu_head`, early boot self-tests, and exported stall-related parameters.
- Important symbols/configuration: Module params `rcu_expedited`, `rcu_normal`, `rcu_normal_after_boot`, `rcu_cpu_stall_*`, and `rcu_self_test`. Runtime policy helpers are `rcu_gp_is_normal()`, `rcu_gp_is_expedited()`, `rcu_async_should_hurry()`, `rcu_async_hurry()/relax()`, `rcu_expedite_gp()/unexpedite_gp()`, and `rcu_end_inkernel_boot()`. Synchronization helpers include `wakeme_after_rcu()` and `__wait_rcu_gp()`. Lockdep-facing exports include `rcu_read_lock_held()`, `rcu_read_lock_bh_held()`, `rcu_read_lock_sched_held()`, and lock maps like `rcu_lock_map`.
- Dependencies: Pulls in core kernel headers, `rcu.h`, `tasks.h`, debugobjects, tracepoints, SRCU, completions, module parameter machinery, and exported synchronization APIs such as `synchronize_rcu()` and `call_rcu()`.
- Integration role: This file centralizes user-visible and subsystem-visible control knobs for RCU behavior. It bridges boot-time defaults to runtime mode, provides common testing and debug plumbing, and exports helpers used widely outside the Tree RCU internals.
- Risks: Several counters are nesting-based atomics (`rcu_async_hurry_nesting`, `rcu_expedited_nesting`), so misuse can silently skew system-wide policy. The early-boot self-test and `__wait_rcu_gp()` helper deduplicate callback function registration by pointer identity, which is efficient but subtle.
- Study notes: Treat this as the “control surface” for RCU rather than the GP algorithm. The most useful reading order is policy toggles, then lockdep/read-lock checks, then wait/debug/self-test helpers.
