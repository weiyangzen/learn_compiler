# Research: sources/bpf-next/fs/proc/namespaces.c

Source group: `group-003653-6bc9d691bfa0`
Grouped report: `Docs/researches/groups/group-003653-6bc9d691bfa0_research.md`

## `sources/bpf-next/fs/proc/namespaces.c`
- Purpose: implements `/proc/<pid>/ns` directory lookup, iteration, readlink, and symlink traversal for task namespaces.
- Important symbols/config: `ns_entries[]` gated by namespace configs, `proc_ns_get_link()`, `proc_ns_readlink()`, `proc_ns_instantiate()`, `proc_ns_dir_readdir()`, `proc_ns_dir_lookup()`, exported inode/file op tables.
- Dependencies/integration: depends on `proc_pid_make_inode()`, `pid_update_inode()`, `ptrace_may_access()`, `ns_get_path()`, `ns_get_name()`, and pid dentry ops. Each namespace entry is represented as a task-specific proc symlink.
- Risks/study notes: access control is central. Both traversal and readlink require ptrace-style permission checks, and lookup names are matched against the static `ns_entries` table only.
