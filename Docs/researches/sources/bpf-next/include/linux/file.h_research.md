# Research: sources/bpf-next/include/linux/file.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/file.h`
- Purpose: high-level file reference/fd acquisition helpers and cleanup-class abstractions for VFS code.
- Important symbols: `struct fd` packed with low-bit flags, `fdget()/fdput()` family, `fget()` family, `FD_PREPARE`, `fd_publish()`, `FD_ADD()`, and cleanup classes via `DEFINE_CLASS`/`DEFINE_FREE`.
- Dependencies/integration: bridges fd table allocation, `struct file` refcounting, and scope-based cleanup infrastructure from `<linux/cleanup.h>`.
- Risks/study notes: low-bit tagging in `struct fd.word` assumes pointer alignment. The newer `fd_prepare`/`FD_ADD` path is designed to unify fd allocation and file ownership transfer; understanding `take_fd()` and destructor behavior is important to avoid double-release bugs.
