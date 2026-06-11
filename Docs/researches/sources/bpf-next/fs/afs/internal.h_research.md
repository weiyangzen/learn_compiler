# Research: sources/bpf-next/fs/afs/internal.h

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/internal.h`
- Purpose: central private header for the AFS client; defines the core object model, state machines, inline helpers, tracing/assertion hooks, and almost all cross-file function prototypes.
- Important symbols/configuration: `struct afs_net`, `afs_cell`, `afs_server`, `afs_volume`, `afs_vnode`, `afs_operation`, `afs_call`, `afs_vl_cursor`; enums for call state, vnode lock state, RO replication, flock emulation; inline helpers for cache invalidation, callback promise management, dentry versioning, call state transitions, and `afs_make_op_call()`.
- Dependencies: heavy kernel integration with VFS, netfs/fscache, RxRPC, keyrings, workqueues, RCU, procfs, DNS resolver, timers, and socket APIs; also includes protocol-facing headers `afs.h` and `afs_vl.h`.
- Integration role: this is the contract surface tying mount/context setup, VL lookup, fileserver rotation, RxRPC transport, vnode validation, callback handling, locking, and `/proc` plumbing into one subsystem.
- Risks: many objects use mixed lifetime schemes (`refcount`, `atomic active`, RCU, workqueues, timers); numerous bitflags and state transitions are coupled across files; flexible arrays plus `__counted_by` depend on correct allocation sizes; inline state mutation on callbacks and server rotation is easy to misuse.
- Study notes: start from `afs_operation` + `afs_call` to understand RPC flow, then `afs_volume`/`afs_server_list` for server selection, then `afs_vnode` + callback fields for coherency.
