# Research: sources/bpf-next/kernel/sched/syscalls.c

Source group: `group-003935-70fcd4a5fcaa`
Grouped report: `Docs/researches/groups/group-003935-70fcd4a5fcaa_research.md`

## `sources/bpf-next/kernel/sched/syscalls.c`
- Purpose: core scheduler syscall and kernel-API implementation for policy, priority, nice, affinity, yield, and RR interval management.
- Important symbols/configuration:
  - Priority logic: `__normal_prio()`, `normal_prio()`, `effective_prio()`, `task_prio()`.
  - Nice handling: `set_user_nice()`, `can_nice()`, `sys_nice`.
  - Scheduler changes: `__sched_setscheduler()`, `_sched_setscheduler()`, `sched_setscheduler*()`, `sched_setattr*()`.
  - Attr parsing: `sched_copy_attr()`, `get_params()`.
  - Affinity: `dl_task_check_affinity()`, `__sched_setaffinity()`, `sched_setaffinity()`, `sched_getaffinity()`.
  - Yielding and RR interval: `do_sched_yield()`, `yield()`, `yield_to()`, `sched_rr_get_interval()`.
  - Uclamp support is integrated via `uclamp_validate()` and `__setscheduler_uclamp()` behind `CONFIG_UCLAMP_TASK`.
- Dependencies:
  - External policy helpers and class selection from `sched.h`.
  - cpusets, LSM hooks, credentials/capabilities, `copy_{from,to}_user`, trace/stat helpers, RT mutex PI, and optional sched-ext checks.
- Integration role:
  - Main userspace entry point into scheduler behavior.
  - Bridges task policy changes into runqueue/class transitions using `task_rq_lock`, `sched_change`, balance callbacks, and cpuset/deadline admission control.
- Risks:
  - Policy changes are highly concurrent; the `recheck` path shows that `p->policy` can change while locks are acquired.
  - Deadline policy changes depend on cpuset stability and root-domain bandwidth checks.
  - PI-aware changes alter dequeue/enqueue behavior and may require replenishment flags.
  - User ABI compatibility is delicate: `sched_attr.size`, legacy reset-on-fork encoding, util-clamp versioning, and mask lengths all have explicit compatibility handling.
- Study notes:
  - `__sched_setscheduler()` is the central control flow to study; most helpers exist to validate or prepare for it.
  - The `scoped_guard(sched_change, ...)` pattern is the key abstraction for safe property mutation while preserving queue state.
  - Affinity code is closely tied to cpusets and deadline admission rules, not just plain mask writes.
