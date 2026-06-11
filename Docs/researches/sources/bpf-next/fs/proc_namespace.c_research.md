# Research: sources/bpf-next/fs/proc_namespace.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/proc_namespace.c`
- Purpose: backs `/proc/<pid>/{mounts,mountinfo,mountstats}` by walking a task’s mount namespace and formatting mount/superblock metadata through seq_file.
- Important symbols: `mounts_open_common()` acquires `task->nsproxy->mnt_ns` and `task->fs` root snapshot; formatters `show_vfsmnt()`, `show_mountinfo()`, `show_vfsstat()`; `mounts_poll()` reports namespace event changes via `ns->event`.
- Dependencies/config: depends on proc internals for `get_proc_task()`, namespace/mount types, LSM hook `security_sb_show_options()`, and seq helpers like `seq_path_root()`.
- Integration role: acts as procfs glue between per-task namespace state and the generic mount traversal logic in `mounts_op` (declared elsewhere), with different file operations selecting different rendering callbacks.
- Risks: open path has multi-object lifetime management (`task`, `mnt_ns`, `root path`) and carefully unwinds on partial failure; output can skip entries outside the caller’s chroot via `SEQ_SKIP`; formatting is tightly coupled to mount flag semantics.
- Study notes: compare the three show functions to see what each proc file promises: `mounts` is fstab-like, `mountinfo` is structured with propagation tags, and `mountstats` is mostly human-readable diagnostics.
