# Research: sources/bpf-next/fs/nfs/iostat.h

Source group: `group-003611-96cd19a35b71`
Grouped report: `Docs/researches/groups/group-003611-96cd19a35b71_research.md`

## `sources/bpf-next/fs/nfs/iostat.h`
Defines per-mount/per-server statistics storage and inline update helpers. Important symbols are `struct nfs_iostats`, `nfs_inc_server_stats()`, `nfs_add_server_stats()`, inode wrappers, and the `nfs_alloc_iostats()` macro using `alloc_percpu()`. Dependencies are percpu accounting, cacheline alignment, and `linux/nfs_iostat.h` counter enums. Integration role: lightweight instrumentation used by client code such as NFSv3 procedure paths to record byte/event counts without locking. Risks/study notes: server objects must own valid `io_stats`; the allocator is intentionally a macro so alloc accounting tags stay distinct.
