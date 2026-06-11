# Research: sources/bpf-next/net/core/dst.c

Source group: `group-004047-d4c5390065c8`
Grouped report: `Docs/researches/groups/group-004047-d4c5390065c8_research.md`

## `sources/bpf-next/net/core/dst.c`
- Purpose: protocol-independent destination cache core, including `dst_entry` initialization/allocation/release and metadata-dst helpers.
- Important symbols: `dst_init()`, `dst_alloc()`, `dst_release()`, `dst_release_immediate()`, `dst_dev_put()`, metric COW helpers, blackhole ops, and metadata allocation/free functions.
- Lifetime model: `dst_init()` holds the backing netdevice via `netdev_hold()`, sets default metrics from `dst_default_metrics`, initializes refcounting with `rcuref_init()`, and accounts entries unless `DST_NOCOUNT` is set. `dst_release()` uses RCU-hurried destruction, while `dst_release_immediate()` tears down synchronously.
- Destruction path: `dst_destroy()` invokes protocol-specific `ops->destroy`, releases the tracked device, drops `lwtstate`, frees either via `metadata_dst_free()` or the destination slab cache, and recursively releases XFRM child dsts if present.
- Integration role: foundational infrastructure for routing stacks, XFRM, lwtunnel, and metadata-bearing tunnel/XFRM dst objects. `dst_dev_put()` is the route-side response to interface teardown, switching the dst to the blackhole device and discard handlers.
- Dependencies: dst metrics, netdevice tracker refs, optional XFRM and DST cache support, lwtunnel state, metadata dst types.
- Risks/study notes: `__metadata_dst_init()` calls `dst_init()` with `dev == NULL`, so the surrounding infrastructure must tolerate null devices for metadata dsts. Metric pointer COW logic is lockless and cmpxchg-based; incorrect callers could race if they ignore the read-only contract.
