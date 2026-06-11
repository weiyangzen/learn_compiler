# Research: sources/bpf-next/kernel/time/timer_migration.c

Source group: `group-003941-87a14728a8f9`
Grouped report: `Docs/researches/groups/group-003941-87a14728a8f9_research.md`

## `sources/bpf-next/kernel/time/timer_migration.c`
- Purpose: Implements the SMP/nohz timer-migration runtime. It builds and maintains a hierarchical `tmigr_group` tree so idle CPUs can delegate migratable timer expiry to designated active “migrator” CPUs instead of keeping every idle CPU awake.
- Important symbols:
  - Global state: `tmigr_root`, `tmigr_level_list`, `tmigr_hierarchy_levels`, `tmigr_crossnode_level`, per-CPU `tmigr_cpu`, `tmigr_available_cpumask`.
  - Fast checks: `tmigr_is_not_available()`, `tmigr_is_isolated()`, `tmigr_check_migrator()`, `tmigr_check_migrator_and_lonely()`, `tmigr_check_lonely()`.
  - Hierarchy walking: `struct tmigr_walk`, `__walk_groups_from()`, `__walk_groups()`, `walk_groups()`.
  - Queue/event maintenance: `tmigr_next_groupevt()`, `tmigr_next_expired_groupevt()`, `tmigr_update_events()`.
  - CPU lifecycle: `tmigr_cpu_activate()`, `tmigr_cpu_deactivate()`, `tmigr_cpu_new_timer()`, `tmigr_quick_check()`.
  - Remote expiry: `tmigr_handle_remote()`, `tmigr_handle_remote_cpu()`, `tmigr_requires_handle_remote()`.
  - Hotplug/setup: `tmigr_cpu_prepare()`, `tmigr_add_cpu()`, `tmigr_setup_groups()`, `tmigr_init()`, isolation helpers and late init.
- Dependencies/configuration:
  - Depends on SMP, CPU hotplug, timerqueue, spinlocks/atomics, housekeeping/isolation APIs, and timer internals via `tick-internal.h`.
  - Runtime isolation exclusion is gated by static key `tmigr_exclude_isolated`, enabled in `late_initcall(tmigr_init_isolation)`.
  - Registration uses CPU hotplug states `CPUHP_TMIGR_PREPARE` and `CPUHP_AP_TMIGR_ONLINE`.
- Integration role:
  - Called by timer-idle and timer-softirq paths to mark CPUs active/inactive, enqueue next global timer, and let the current migrator expire remote idle timers.
  - Integrates with timekeeping/timer-base locking rules explicitly: timer base locks must precede tmigr locks.
  - Hooks CPU availability to both hotplug and cpuset/isolation transitions.
- Risks:
  - Concurrency is the core hazard: correctness relies on `migr_state.seq`, atomic cmpxchg loops, and specific acquire/release pairings around `parent` publication and state propagation.
  - `ignore` is intentionally updated locklessly on active path; comments note benign stale observations, but this makes reasoning subtle.
  - Topology expansion when CPUs first appear can change the root while walkers run; comments document that early wakeups are tolerated, but missed events are not.
  - Multiple 32-bit special cases (`next_expiry`, `wakeup`) require locking for consistent reads.
- Study notes:
  - The large prologue is essential design documentation, not boilerplate; it explains the sequence-counter race, last-CPU-idle race, and post-remote-expiry queue update requirement.
  - Read this file together with `timer_migration.h`; most field semantics are split between the header comments and these state-transition routines.
  - A useful mental model is two mostly separate concerns: `migr_state` tracks active/migrator membership, while timerqueues plus `next_expiry` track actual pending work.
