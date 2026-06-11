# Research: sources/bpf-next/fs/proc/fd.h

Source group: `group-003652-a4983298a27f`
Grouped report: `Docs/researches/groups/group-003652-a4983298a27f_research.md`

## `sources/bpf-next/fs/proc/fd.h`
- Purpose: local declarations for proc fd/fdinfo support.
- Important symbols: externs for `proc_fd_operations`, `proc_fd_inode_operations`, `proc_fdinfo_operations`, `proc_fdinfo_inode_operations`, `proc_fd_permission()`, and inline helper `proc_fd()`.
- Dependencies: `PROC_I(inode)->fd` storage in proc inodes.
- Integration role: small header used by `base.c` and related proc code to hook fd directories into pid entry tables.
- Risks: minimal; the inline accessor assumes the inode is a proc inode with an fd field set.
- Study notes: this header mostly documents the public surface of `fd.c` within procfs.
