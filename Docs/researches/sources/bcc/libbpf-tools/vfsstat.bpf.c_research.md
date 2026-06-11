# Research: sources/bcc/libbpf-tools/vfsstat.bpf.c

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/vfsstat.bpf.c`
eBPF counter for selected VFS operations. It increments BSS array `stats[S_MAXSTAT]` on `vfs_read`, `vfs_write`, `vfs_fsync`, `vfs_open`, `vfs_create`, `vfs_unlink`, `vfs_mkdir`, and `vfs_rmdir`, with both kprobe and fentry variants compiled in. The design is intentionally minimal: no filtering, just global rate counting.
