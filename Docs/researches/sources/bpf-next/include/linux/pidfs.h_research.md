# Research: sources/bpf-next/include/linux/pidfs.h

Source group: `group-003798-74f91a17cb5f`
Grouped report: `Docs/researches/groups/group-003798-74f91a17cb5f_research.md`

## `sources/bpf-next/include/linux/pidfs.h`
- Purpose: API surface for pidfs integration.
- Important symbols/config: file allocation and registration hooks like `pidfs_alloc_file()`, `pidfs_prepare_pid()`, `pidfs_add_pid()`, `pidfs_remove_pid()`, `pidfs_exit()`, `pidfs_register_pid()`, `pidfs_free_pid()`, and exported `pidfs_dentry_operations`.
- Dependencies/integration: complements the pid-related fields embedded in `struct pid` and links PID lifetime to filesystem/dentry objects and optional coredump handling.
- Risks/study notes: this header is declaration-only, so the main insight is that pidfs is tightly integrated into PID allocation/lifetime rather than being a pure consumer layer.
