# Research: sources/bpf-next/kernel/hung_task.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/hung_task.c`
Hung-task detector built around `khungtaskd`: scans tasks for long-lived `TASK_UNINTERRUPTIBLE` states, tracks switch counts/timestamps in `task_is_hung()`, prints diagnostics in `hung_task_info()`, and optionally panics after thresholded reports. Key configuration surfaces are sysctls (`hung_task_timeout_secs`, `check_interval`, `warnings`, `panic`, `detect_count`, `hung_task_sys_info`), suspend notifiers, and optional blocker reporting under `CONFIG_DETECT_HUNG_TASK_BLOCKER`. Integration touches scheduler state, RCU, panic/sysctl/PM subsystems, and `sys_info()` dumping; main risks are scan cost, lockless task-state interpretation, and noisy/expensive diagnostics on stressed systems.
