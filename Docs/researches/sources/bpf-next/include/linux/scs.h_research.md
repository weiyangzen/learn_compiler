# Research: sources/bpf-next/include/linux/scs.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/scs.h`
- Purpose: public Shadow Call Stack support header for task lifecycle management and runtime enablement checks.
- Important symbols/configuration: under `CONFIG_SHADOW_CALL_STACK`, it defines allocation sizing (`SCS_ORDER`, `SCS_SIZE`), allocation/free/init APIs, task accessors (`task_scs`, `task_scs_sp`), end-of-stack sentinel `SCS_END_MAGIC`, corruption check `task_scs_end_corrupted()`, and dynamic enablement through `dynamic_scs_enabled` plus `CONFIG_DYNAMIC_SCS`.
- Dependencies/integration/risk/study notes: integrates with `task_struct` / `thread_info` state and low-level task setup paths. Risks are pointer arithmetic on shadow stacks, sentinel corruption detection relying on exact layout, and semantic differences between built-in and dynamically enabled SCS. Study the `task_scs_*` accessors and the config split; the disabled stubs keep callers simple.
