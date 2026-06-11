# Research: sources/bpf-next/include/linux/backing-dev-defs.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/backing-dev-defs.h`
- Purpose: structural definitions for writeback/backing-device state. It is the low-level data-model header behind BDI and cgroup writeback.
- Important symbols: `struct bdi_writeback` is the core per-writeback state holder; `struct backing_dev_info` is the top-level backing device record; `enum wb_state`, `enum wb_stat_item`, and `enum wb_reason` define state bits, counters, and writeback triggers; `struct wb_completion` supports waiting on queued writeback work.
- Dependencies: pulls in list/radix-tree/rbtree/spinlock/percpu-counter/percpu-ref/flex_proportions/workqueue/kref/refcount infrastructure. Many fields only exist under `CONFIG_CGROUP_WRITEBACK`.
- Integration role: this header shapes how the VFS and writeback code track dirty inodes, throttle dirtying, attach writeback instances to memcg/blkcg, and schedule background bandwidth estimation and flushing work.
- Risks: high concurrency sensitivity. Multiple list heads, atomic bit states, percpu counters, and conditional refcounting mean callers must obey locking/ref rules exactly. The root `wb` is special-cased repeatedly, so misuse of helper functions around cgroup-enabled vs disabled builds is easy.
- Study notes: read alongside the helper API in `backing-dev.h`; the data layout explains why those helpers distinguish root wb vs cgroup wb and why `wb_waitq`, `tot_write_bandwidth`, and `dirty_ratelimit` exist.
