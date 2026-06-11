# Research: sources/bpf-next/kernel/sched/core_sched.c

Source group: `group-003932-7acf04ef7d94`
Grouped report: `Docs/researches/groups/group-003932-7acf04ef7d94_research.md`

## `sources/bpf-next/kernel/sched/core_sched.c`
- Purpose: manages per-task core-scheduling cookies so SMT siblings can be co-scheduled only with compatible tasks; also exposes the `PR_SCHED_CORE` control path.
- Important symbols: `sched_core_alloc_cookie()`, `sched_core_get/put_cookie()`, `sched_core_update_cookie()`, `sched_core_share_pid()`, and under `CONFIG_SCHEDSTATS` the force-idle accounting helpers `__sched_core_account_forceidle()` / `__sched_core_tick()`.
- Dependencies/integration: relies on `sched.h` runqueue helpers (`task_rq_lock()`, `sched_core_enqueue/dequeue()`, `resched_curr()`), task lifetime APIs (`get_task_struct()`), pid iteration, `ptrace_may_access()`, and `put_user()` for the prctl ABI.
- Risks/study notes: cookie lifetime is manual and refcounted by pointer value; correctness depends on lock ordering (`pi_lock`, rq lock, tasklist lock), core-sched enablement invariants, and race-safe enqueue/dequeue around live cookie changes. `PR_SCHED_CORE_GET` hashes the cookie before returning it, so user-visible IDs are not raw pointers.
