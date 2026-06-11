# Research: sources/bpf-next/kernel/groups.c

Source group: `group-003915-721e09cc581e`
Grouped report: `Docs/researches/groups/group-003915-721e09cc581e_research.md`

## `sources/bpf-next/kernel/groups.c`
Supplementary-group credential management: alloc/free/sort/search of `struct group_info`, user/kernel translation via namespace-aware `groups_to_user()` and `groups_from_user()`, and credential installation through `set_groups()` / `set_current_groups()`. Syscalls `getgroups` and `setgroups` enforce `NGROUPS_MAX`, `may_setgroups()` capability checks, and LSM validation through `security_task_fix_setgroups()`. Integration is with creds, user namespaces, and syscalls; notable risks are dependence on sorted group arrays for `groups_search()` correctness and user-copy / ID-mapping failure paths.
