# Research: sources/bpf-next/kernel/sched/cputime.c

Source group: `group-003932-7acf04ef7d94`
Grouped report: `Docs/researches/groups/group-003932-7acf04ef7d94_research.md`

## `sources/bpf-next/kernel/sched/cputime.c`
- Purpose: central CPU time accounting layer for user/system/guest/idle/IRQ/steal time, with both tick-based and virtual-time-based backends and cgroup propagation.
- Important symbols: accounting entry points `account_user_time()`, `account_system_time()`, `account_idle_time()`, `account_process_tick()`, `thread_group_cputime()`, `cputime_adjust()`, plus config-specific subsystems for IRQ-time accounting and generic/native virtual CPU accounting.
- Dependencies/integration: feeds `kernel_cpustat`, task fields (`utime/stime/gtime`), cgroup hooks (`cgroup_account_cputime_field()`), taskstats/acct, runqueue clocks, paravirt steal accounting, and core-sched force-idle accounting.
- Risks/study notes: much of the complexity is config-driven (`CONFIG_IRQ_TIME_ACCOUNTING`, `CONFIG_VIRT_CPU_ACCOUNTING_*`, `CONFIG_PARAVIRT`, `CONFIG_SCHED_CORE`). Important concurrency patterns are seqcount-protected `vtime`, lock-protected `prev_cputime`, and deliberate acceptance of slightly racy per-CPU IRQ snapshots.
