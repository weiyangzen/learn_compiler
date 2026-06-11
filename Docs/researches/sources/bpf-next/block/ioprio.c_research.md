# Research: sources/bpf-next/block/ioprio.c

Source group: `group-000966-d5e349ffd190`
Grouped report: `Docs/researches/groups/group-000966-d5e349ffd190_research.md`

## `sources/bpf-next/block/ioprio.c`
- Purpose: implements `ioprio_set(2)` and `ioprio_get(2)` syscalls and validation for per-task I/O priority.
- Important symbols: `ioprio_check_cap()`, `SYSCALL_DEFINE3(ioprio_set, ...)`, `SYSCALL_DEFINE2(ioprio_get, ...)`, `get_task_ioprio()`, `get_task_raw_ioprio()`.
- Dependencies: task lookup by pid/pgrp/user, security hooks (`security_task_getioprio`), `set_task_ioprio()`, task list traversal, capability checks.
- Integration role: exposes userspace API that later influences scheduler behavior such as mq-deadline priority mapping.
- Risks/study notes: class `IOPRIO_CLASS_RT` requires elevated privilege; `ioprio_get(PROCESS)` preserves raw unset-vs-derived semantics, while group/user queries return the “best” priority seen; iteration holds RCU plus tasklist locks in different cases.
