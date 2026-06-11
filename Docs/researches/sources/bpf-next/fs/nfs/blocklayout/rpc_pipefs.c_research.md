# Research: sources/bpf-next/fs/nfs/blocklayout/rpc_pipefs.c

Source group: `group-003608-bc8f955b3c68`
Grouped report: `Docs/researches/groups/group-003608-bc8f955b3c68_research.md`

## `sources/bpf-next/fs/nfs/blocklayout/rpc_pipefs.c`
- Purpose: implements the rpc_pipefs/userland upcall path used by block layout code to resolve a “simple” volume signature into a Linux `dev_t`.
- Important symbols: `bl_resolve_deviceid()` builds a `BL_DEVICE_MOUNT` message, queues it to `nn->bl_device_pipe`, sleeps for a downcall reply, and returns `MKDEV(reply->major, reply->minor)`; `bl_pipe_downcall()` stores the daemon reply and wakes waiters.
- Dependencies: per-net NFS state (`struct nfs_net`), rpc_pipefs APIs (`rpc_mkpipe_data`, `rpc_queue_upcall`, `rpc_pipefs_notifier_register`), and the blocklayout message structs from `blocklayout.h`.
- Integration role: `dev.c` calls `bl_resolve_deviceid()` when a device must be found from on-wire signatures instead of stable by-id SCSI names.
- Risks: `bl_resolve_deviceid()` serializes all requests with `nn->bl_mutex` and then sleeps with `schedule()` without a timeout in this file, so a missing or wedged userspace daemon can stall callers indefinitely; reply storage is a single shared `nn->bl_mount_reply`, so correctness depends on strict serialization.
- Study notes: pipe creation is per-network namespace, but mount/umount registration is also wired through the rpc_pipefs notifier so each mounted pipefs instance gets a `blocklayout` pipe entry.
