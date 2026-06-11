# Research: sources/bpf-next/fs/devpts/inode.c

Source group: `group-003559-ed48c6b5142e`
Grouped report: `Docs/researches/groups/group-003559-ed48c6b5142e_research.md`

## `sources/bpf-next/fs/devpts/inode.c`
- Purpose: devpts filesystem implementation for PTY slave nodes and the per-mount `ptmx` node, including mount options, mount discovery, and PTY index allocation.
- Important symbols/configuration: global PTY limits via sysctl table (`max`, `reserve`, `nr`); mount options in `struct pts_mount_opts` (`uid`, `gid`, `mode`, `ptmxmode`, `newinstance`, `max`); per-superblock `struct pts_fs_info` with `allocated_ptys`, `sb`, `ptmx_inode`; filesystem type `devpts_fs_type`.
- Dependencies: fs_context and mount helpers, ida allocator, TTY/device number constants, dcache helpers (`d_make_root`, `d_make_persistent`, `d_make_discardable`), fsnotify, sysctl.
- Integration role: provides the namespace-aware `/dev/pts` backing store used by PTY code. External PTY code calls `devpts_new_index()`, `devpts_pty_new()`, `devpts_get_priv()`, `devpts_pty_kill()`, `devpts_acquire()/release()`, and `devpts_mntget()`.
- Risks: PTY accounting is global (`pty_count`) but IDs are per-instance (`ida`); remount intentionally updates most options wholesale except reserve; `devpts_mntget()` path resolution around bind mounts is subtle; `ptmx` inode is stored as borrowed state and updated on remount.
- Study notes: separate filesystem setup (`devpts_fill_super`, `mknod_ptmx`) from runtime PTY lifecycle (`devpts_new_index`, `devpts_pty_new`, `devpts_pty_kill`); note that created slave dentries are made persistent then immediately `dput()`’d.
