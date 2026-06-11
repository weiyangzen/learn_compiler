# Research: sources/bpf-next/include/linux/freezer.h

Source group: `group-003757-5b5527aec2bd`
Grouped report: `Docs/researches/groups/group-003757-5b5527aec2bd_research.md`

## `sources/bpf-next/include/linux/freezer.h`
- Purpose: process/kernel-thread freezer API for suspend/hibernate and cgroup1 freezer interactions.
- Important symbols/config:
  - Global state: `freezer_active` static key, `pm_freezing`, `pm_nosig_freezing`, `freeze_timeout_msecs`.
  - Query helpers `frozen()`, `freezing()`, `cgroup1_freezing()`.
  - Core operations: `freeze_processes`, `freeze_kernel_threads`, thaw variants, `freeze_task`, `set_freezable`.
  - `try_to_freeze()` is the common cooperative check, calling `__refrigerator(false)` after lock debugging.
  - Full API is behind `CONFIG_FREEZER`; otherwise mostly `false`, no-ops, or `-ENOSYS`.
- Dependencies: scheduler, wait queues, atomics, jump labels, debug locks.
- Integration role: common power-management coordination mechanism that tasks opt into cooperatively.
- Risks: the distinction between PM freezer/cgroup1 freezer and cgroup2 freezer is explicit; assuming all freezer mechanisms share this path would be wrong. `try_to_freeze()` may sleep.
- Study notes: the static key is the hot-path optimization; most tasks can cheaply skip freezer logic when inactive.
