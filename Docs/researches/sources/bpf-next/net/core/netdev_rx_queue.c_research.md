# Research: sources/bpf-next/net/core/netdev_rx_queue.c

Source group: `group-004050-cf5c8ec07820`
Grouped report: `Docs/researches/groups/group-004050-cf5c8ec07820_research.md`

## `sources/bpf-next/net/core/netdev_rx_queue.c`
- Purpose: implements RX queue leasing, memory-provider attach/detach, and queue restart/reconfiguration.
- Important symbols: `netdev_rx_queue_lease()` / `netdev_rx_queue_unlease()` cross-link physical and virtual RX queues and hold a netdev reference; `__netif_get_rx_queue_lease()` resolves lease directionally; `netdev_rx_queue_reconfig()` allocates new queue memory, validates memory-provider compatibility, stops/restarts queues, and restores old state on failure; `netif_mp_open_rxq()` / `netif_mp_close_rxq()` manage memory-provider installs, including leased queues; `netif_rxq_cleanup_unlease()` tears down MP state when unleasing.
- Dependencies/config: depends on `queue_mgmt_ops` callbacks (`ndo_queue_stop/start/mem_alloc/mem_free`), page-pool provider validation, XDP/AF_XDP exclusions, and the virtual-vs-physical `dev.parent` convention.
- Integration role: core state transition engine behind netlink queue leasing and page-pool memory-provider workflows.
- Risks: recovery path after failed restart only `WARN`s and may leave the old RX queue unhealthy; MP install mutates `rxq->mp_params` before full reconfig completes and relies on rollback; lease traversal direction must stay consistent or callers get `NULL`/`WARN`s.
- Study notes: follow the two-layer pattern: public wrappers resolve lease/locking, private helpers mutate queue state on the physical queue.
