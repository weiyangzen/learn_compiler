# Research: sources/bpf-next/include/linux/sched/cputime.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/cputime.h`
Purpose: task and thread-group CPU time accounting API shared by scheduler, timers, and proc/stat style users. It abstracts config-specific accounting implementations and provides inline group update helpers.
Key symbols: `task_cputime()`, `task_gtime()`, `task_cputime_scaled()`, adjusted/group accounting functions, `get_running_cputimer()`, `account_group_*()` helpers, `prev_cputime_init()`, `task_sched_runtime()`, paravirt steal-clock hooks.
Integration / risks / study notes: semantics vary significantly with `CONFIG_VIRT_CPU_ACCOUNTING_GEN`, `CONFIG_ARCH_HAS_SCALED_CPUTIME`, `CONFIG_POSIX_TIMERS`, and paravirt options. The `get_running_cputimer()` checks around `timers_active` and `tsk->sighand` show subtle exit-time consistency rules between POSIX timers and aggregated cputime.
