# Research: sources/bpf-next/include/linux/sched/rt.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/rt.h`
Purpose: RT scheduler classification and rt-mutex scheduler hooks. It distinguishes RT vs RT-or-DL tasks and exposes priority inheritance adjustment entry points.
Key symbols: `rt_prio()`, `rt_or_dl_prio()`, `rt_task()`, `rt_or_dl_task()`, `rt_or_dl_task_policy()`, rt-mutex schedule/pre/post hooks, `rt_mutex_get_top_task()`, `rt_mutex_setprio()`, `normalize_rt_tasks()`, `RR_TIMESLICE`.
Integration / risks / study notes: effective-priority helpers include PI-boosted tasks, while policy helpers do not; callers must choose intentionally. RT mutex helpers are only meaningful with `CONFIG_RT_MUTEXES`, otherwise top-task queries collapse to `NULL`.
