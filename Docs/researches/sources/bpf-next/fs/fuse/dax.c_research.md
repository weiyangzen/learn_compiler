# Research: sources/bpf-next/fs/fuse/dax.c

Source group: `group-003585-c4b01aee67b0`
Grouped report: `Docs/researches/groups/group-003585-c4b01aee67b0_research.md`

## `sources/bpf-next/fs/fuse/dax.c`
- **Purpose:** Implements FUSE DAX support, mapping host page cache/direct-access memory into guest/kernel address space and managing a reusable pool of window mappings.
- **Important symbols:** `struct fuse_dax_mapping`, `struct fuse_inode_dax`, and `struct fuse_conn_dax` hold per-range, per-inode, and per-connection state; `fuse_iomap_begin/end` back DAX read/write/fault paths; `fuse_setup_one_mapping` and `fuse_send_removemapping` talk to the daemon; reclaim paths include `alloc_dax_mapping_reclaim`, `inode_inline_reclaim_one_dmap`, `try_to_free_dmap_chunks`, and delayed worker `fuse_dax_free_mem_worker`; `fuse_dax_mmap`, `fuse_dax_read_iter`, and `fuse_dax_write_iter` expose VFS entry points.
- **Dependencies/config:** Requires `CONFIG_FUSE_DAX`, `iomap`, `dax`, interval trees, invalidate locks, workqueues, and FUSE opcodes `FUSE_SETUPMAPPING` / `FUSE_REMOVEMAPPING`.
- **Integration role:** This is the performance-critical optional data path for virtio-fs/FUSE DAX, integrating with page faults, mmap, read/write, inode eviction, and daemon-managed memory windows.
- **Risks:** Concurrency is complex: interval-tree state, mapping invalidate locks, DAX layout breaking, refcounted live mappings, and background reclaim all interact. There are many retry/EAGAIN paths and several comments about deadlock avoidance.
- **Study notes:** Study in layers: pool allocation/reclaim, per-inode tree lookup, iomap hooks, then fault/write/mmap entry points. The distinction between free ranges and busy ranges is central.
