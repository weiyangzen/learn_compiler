# Research: sources/bpf-next/fs/fuse/control.c

Source group: `group-003585-c4b01aee67b0`
Grouped report: `Docs/researches/groups/group-003585-c4b01aee67b0_research.md`

## `sources/bpf-next/fs/fuse/control.c`
- **Purpose:** Implements the `fusectl` pseudo-filesystem that exposes per-connection control files such as `waiting`, `abort`, `max_background`, and `congestion_threshold`.
- **Important symbols:** `fuse_ctl_add_conn` creates a per-connection directory and files; file ops like `fuse_conn_abort_write`, `fuse_conn_waiting_read`, `fuse_conn_max_background_write`, and `fuse_conn_congestion_threshold_write` expose control/state; `fuse_ctl_fill_super` builds the singleton filesystem instance.
- **Dependencies/config:** Uses `simple_fill_super`, `get_tree_single`, dentry/inode helpers, `fuse_mutex`, global `fuse_conn_list`, and mount API `fs_context` ops.
- **Integration role:** Operational/debug control surface for running FUSE connections, updated when connections appear or disappear.
- **Risks:** Singleton superblock guarded by `fuse_mutex`; writes enforce limits and privilege checks, but stale dentries are handled by nulling `i_private`, so readers must tolerate disappearing connections.
- **Study notes:** This is purely control-plane code; it does not transport FUSE requests, but it mutates scheduling knobs consumed by request machinery in `dev.c`.
