# Research: sources/bpf-next/kernel/sched/cpuacct.c

Source group: `group-003932-7acf04ef7d94`
Grouped report: `Docs/researches/groups/group-003932-7acf04ef7d94_research.md`

## `sources/bpf-next/kernel/sched/cpuacct.c`
- Purpose: legacy cgroup CPU accounting controller that accumulates per-cgroup CPU usage and exports it through cgroup files like `usage`, `usage_user`, `usage_sys`, `usage_percpu*`, `usage_all`, and `stat`.
- Important symbols: `struct cpuacct`, `cpuacct_css_alloc/free()`, `cpuacct_cpuusage_read/write()`, `cpuacct_charge()`, `cpuacct_account_field()`, and the `files[]` `cftype` table registered via `cpuacct_cgrp_subsys`.
- Dependencies/integration: built on cgroup CSS APIs, per-CPU storage, `kernel_cpustat`, and scheduler-side hooks that call `cpuacct_charge()` and `cpuacct_account_field()` when task execution time is charged.
- Risks/study notes: 32-bit safety depends on taking `rq->lock` around 64-bit reads/writes; resets are intentionally disallowed for the root cpuacct; accounting propagates up the cpuacct parent chain, so hierarchy cost is proportional to ancestry depth.
