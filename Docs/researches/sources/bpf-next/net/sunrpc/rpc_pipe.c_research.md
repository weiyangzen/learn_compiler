# Research: sources/bpf-next/net/sunrpc/rpc_pipe.c

Source group: `group-004145-32445d84fa23`
Grouped report: `Docs/researches/groups/group-004145-32445d84fa23_research.md`

## `sources/bpf-next/net/sunrpc/rpc_pipe.c`
- **Purpose:** Implements `rpc_pipefs`, the kernel/userspace control filesystem used by SunRPC clients and auth helpers (notably gssd) for upcalls, downcalls, per-client directories, and cache-related files.
- **Important symbols:** `rpc_queue_upcall`, `rpc_pipe_generic_upcall`, `rpc_mkpipe_dentry`, `rpc_unlink`, `rpc_create_client_dir`, `rpc_create_cache_dir`, `rpc_pipefs_init_net`, `rpc_get_sb_net`, `gssd_running`. `struct rpc_pipe` state is driven by `nreaders`, `nwriters`, `pipe`, `in_upcall`, `pipelen`, `queue_timeout`, and `ops`.
- **Filesystem/config role:** Registers `rpc_pipe_fs_type` as `rpc_pipefs`; `rpc_fill_super` builds top-level directories (`lockd`, `mount`, `nfs`, `cache`, `nfsd`, etc.) plus a dummy `gssd/clntXX/gssd` pipe and `info` file to satisfy userland expectations.
- **Dependencies/integration:** Tied to `sunrpc_net` (`pipefs_sb`, `pipefs_sb_lock`, `gssd_dummy`), `rpciod_workqueue` for delayed timeout purging, notifier chains for mount/umount events, and cache file ops from `linux/sunrpc/cache.h`.
- **Concurrency/lifetime risks:** Heavy lock interplay between inode locks, `pipe->lock`, waitqueues, and delayed work. `pipe->dentry` is explicitly “borrowed”, so teardown order matters. Read-side per-file `private_data` holds in-flight messages that must be unlinked/destroyed correctly on release.
- **Study notes:** Follow the message lifecycle: `rpc_queue_upcall` -> `rpc_pipe_read` moves items from `pipe` to `in_upcall` -> `ops->upcall` copies data -> message destroyed on completion/error. The other major path is mount population plus client/cache directory object creation.
