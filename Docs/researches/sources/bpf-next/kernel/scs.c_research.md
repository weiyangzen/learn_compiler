# Research: sources/bpf-next/kernel/scs.c

Source group: `group-003936-341bfab8a4c5`
Grouped report: `Docs/researches/groups/group-003936-341bfab8a4c5_research.md`

## `sources/bpf-next/kernel/scs.c`
- Purpose: generic Shadow Call Stack support for allocating, caching, accounting, and freeing per-task shadow stacks.
- Important symbols/config: `CONFIG_DYNAMIC_SCS` gates the `dynamic_scs_enabled` static key. `scs_alloc()`, `scs_free()`, `scs_prepare()`, `scs_release()`, and `scs_init()` are the main lifecycle entry points. `NR_CACHED_SCS` defines a small per-CPU cache.
- Dependencies: uses vmalloc-backed memory, KASAN poisoning/unpoisoning, per-CPU storage, CPU hotplug callbacks, and task SCS accessors like `task_scs()` / `task_scs_sp()`. `__scs_account()` updates `NR_KERNEL_SCS_KB`.
- Integration role: attaches a shadow stack to each task when SCS is enabled, with hotplug cleanup for cached stacks and debug-time usage tracking on release.
- Risks: free path may run in interrupt context, so it cannot sleep and falls back to per-CPU cache or `vfree_atomic()`. KASAN state must be toggled carefully around reuse/free. Corruption is only explicitly checked at release via `task_scs_end_corrupted()`.
- Study notes: `__scs_alloc()` first reuses per-CPU cached stacks before vmalloc. `scs_check_usage()` only reports under `CONFIG_DEBUG_STACK_USAGE`, scanning until it reaches the SCS end magic marker region.
