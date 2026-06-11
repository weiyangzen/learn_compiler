# Research: sources/bpf-next/kernel/freezer.c

Source group: `group-003914-ecf58faf978d`
Grouped report: `Docs/researches/groups/group-003914-ecf58faf978d_research.md`

## `sources/bpf-next/kernel/freezer.c`
- Purpose: implements task freezing/thawing used by PM suspend and cgroup freezer paths.
- Important symbols/config: global freezer state via static key `freezer_active`, booleans `pm_freezing` and `pm_nosig_freezing`, lock `freezer_lock`, state helpers `freezing_slow_path()`, `frozen()`, `__refrigerator()`, `freeze_task()`, `__thaw_task()`, `thaw_process()`, and `set_freezable()`.
- Dependencies: task state bits (`TASK_FROZEN`, `TASK_FREEZABLE`, stopped/traced states), per-task flags (`PF_NOFREEZE`, `PF_SUSPEND_TASK`, `PF_KTHREAD`), OOM victim detection, kthread stop handling, signal wakeups, and cgroup freezer checks.
- Integration role: tasks opt in through `set_freezable()` / `try_to_freeze()`, freezer controllers test `freezing()`, and freezing transitions are serialized under `freezer_lock` plus task-local locks like `pi_lock` and sighand locks.
- Risks: task-state manipulation is subtle. `__set_task_frozen()` can only safely freeze specific states; waking and restoring saved state must not lose legitimate wakeups. Freezing tasks with lockdep depth is explicitly warned against.
- Study notes: the key model is “request freeze, force task into `TASK_FROZEN`, later restore `saved_state` or wake it.” Read `__refrigerator()` and `__restore_freezer_state()` together to understand the steady-state loop.
