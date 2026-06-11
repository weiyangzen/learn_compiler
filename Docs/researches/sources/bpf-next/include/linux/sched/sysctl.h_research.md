# Research: sources/bpf-next/include/linux/sched/sysctl.h

Source group: `group-003809-beafd5398091`
Grouped report: `Docs/researches/groups/group-003809-beafd5398091_research.md`

## `sources/bpf-next/include/linux/sched/sysctl.h`
Purpose: scheduler-related sysctl value declarations and tunable enums. It exposes hung-task timeout, NUMA balancing mode, and tunable scaling modes.
Key symbols: `sysctl_hung_task_timeout_secs`, `enum sched_tunable_scaling`, `NUMA_BALANCING_*`, `sysctl_numa_balancing_mode`.
Integration / risks / study notes: absent features are represented as constants/macros, avoiding caller ifdefs. The NUMA balancing mode values are bitmasks, not a single enum state.
