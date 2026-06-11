# Research: sources/bpf-next/include/linux/shm.h

Source group: `group-003811-ff700a36cf12`
Grouped report: `Docs/researches/groups/group-003811-ff700a36cf12_research.md`

## `sources/bpf-next/include/linux/shm.h`
- Purpose: SysV shared-memory task attachment API and per-task bookkeeping wrapper.
- Important symbols: `struct sysv_shm`, `do_shmat()`, `exit_shm()`, `shm_init_task()`.
- Dependencies/configuration: behavior is fully gated by `CONFIG_SYSVIPC`; without it, the struct is empty and helpers become stubs returning `-ENOSYS` or no-op.
- Integration role: task lifecycle code can uniformly initialize/tear down SysV SHM state regardless of config.
- Risks: callers must handle `-ENOSYS` on non-SYSVIPC kernels; the visible API hides that the task struct layout changes meaningfully with config.
- Study notes: `shm_init_task()` is the main compile-time abstraction point for task initialization.
