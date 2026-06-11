# Research: sources/bpf-next/fs/proc/nommu.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/nommu.c`
- Purpose: NOMMU-only `/proc/maps` implementation for the global `vm_region` tree, not per-process VMAs.
- Important symbols/config: `nommu_region_show()`, seq ops over `nommu_region_tree`, `proc_nommu_init()`. Registered with `proc_create_seq("maps", ...)`.
- Dependencies/integration: uses `nommu_region_sem`, `vm_region`, and file/path helpers. This is separate from per-task `task_nommu.c`.
- Risks/study notes: semantics differ sharply from MMU builds: it lists kernel-known regions in a flat global tree. Output permissions include uppercase `S`/lowercase `s` distinction for shared mappings.
