# Research: sources/bpf-next/net/core/neighbour.c

Source group: `group-004049-efe89965231c`
Grouped report: `Docs/researches/groups/group-004049-efe89965231c_research.md`

## `sources/bpf-next/net/core/neighbour.c`
- Purpose: core neighbor-cache implementation for ARP/ND style L2 address resolution, including entry lifecycle, lookup/create/update/delete, garbage collection, proxy neighbors, and user-space control/reporting.
- Important symbols/config:
  - Locking model is documented up front: `tbl->lock` protects hash buckets; `neigh->lock` protects per-entry state, timer, queue; refcounts prevent destruction.
  - Allocation and hashing: `neigh_alloc()`, `neigh_hash_alloc()`, `neigh_hash_grow()`, `neigh_lookup()`, `___neigh_create()`.
  - Lifecycle/GC: `neigh_remove_one()`, `neigh_forced_gc()`, `neigh_periodic_work()`, `neigh_flush_*()`, `neigh_destroy()`.
  - State machine/timers: `neigh_timer_handler()`, `__neigh_event_send()`, `__neigh_update()`, `neigh_connect()`, `neigh_suspect()`, `neigh_invalidate()`, `neigh_probe()`.
  - Proxy neighbors: `pneigh_lookup/create/delete/ifdown`, `pneigh_enqueue()`, `neigh_proxy_process()`.
  - User interfaces: rtnetlink handlers `neigh_add/delete/get/dump_info`, table ops `neightbl_*`, procfs stats, sysctl registration.
- Dependencies:
  - Heavy use of RCU, spin/rw locks, timers, delayed work, skb queues, `net_device_ops` neighbor hooks, per-cpu stats, rtnetlink/netlink attribute parsing, procfs/sysctl, and `trace/events/neigh.h`.
  - Protocol/device callbacks are injected via `tbl->constructor`, `pconstructor`, `pdestructor`, `neigh_setup`, `ndo_neigh_construct/destroy`, `header_ops`, and `ops->solicit/error_report/output`.
- Integration role: central shared infrastructure under IPv4 ARP and IPv6 ND tables (`AF_INET`/`AF_INET6`), with exported helpers used by drivers and protocol stacks (`neigh_lookup`, `__neigh_create`, `neigh_update`, `neigh_xmit`, etc.).
- Risks:
  - Concurrency is the dominant hazard: many paths rely on precise ordering of RCU, table lock, entry lock, and refcount transitions.
  - State updates intentionally avoid “clever” callbacks while holding core locks; violating that elsewhere would deadlock easily.
  - Netlink/sysctl paths mutate live parameters and flags such as `NTF_EXT_LEARNED`, `NTF_MANAGED`, `NTF_EXT_VALIDATED`; semantics are subtle and tied to GC exemptions.
- Study notes:
  - Read in layers: table/hash management, per-entry NUD state machine, proxy-neighbor side path, then rtnetlink/sysctl/proc interfaces.
  - The file doubles as the ABI boundary for neighbor configuration/reporting, not just cache internals.
