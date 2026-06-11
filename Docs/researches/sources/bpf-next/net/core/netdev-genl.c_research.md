# Research: sources/bpf-next/net/core/netdev-genl.c

Source group: `group-004050-cf5c8ec07820`
Grouped report: `Docs/researches/groups/group-004050-cf5c8ec07820_research.md`

## `sources/bpf-next/net/core/netdev-genl.c`
- Purpose: generic-netlink control plane for netdev management state, NAPI, queue metadata, queue stats, DMA-buf binding, and virtual RX queue leasing/creation; also emits multicast notifications on device and page-pool related state changes through `netdev_nl_family`.
- Important symbols: `netdev_nl_dev_fill()` serializes device XDP/XSK capability bits; `netdev_nl_napi_*` get/set/dump NAPI attributes; `netdev_nl_queue_*` exposes RX/TX queue metadata including lease and memory-provider state; `netdev_nl_qstats_get_dumpit()` exports queue/base stats via `stat_ops`; `netdev_nl_bind_rx_doit()` / `netdev_nl_bind_tx_doit()` bind DMA-bufs; `netdev_nl_queue_create_doit()` creates a virtual RX queue and leases a physical queue into it.
- Dependencies/config: heavy use of rtnetlink/netdev locking helpers, generated netlink policy/IDs from `netdev-genl-gen.h`, `devmem` DMA-buf helpers, XDP/XSK compile-time gates, and queue/stat callbacks hanging off `struct net_device`.
- Integration role: user space sees a structured ABI for advanced queue management, page-pool/memory-provider discovery, and device capability changes; drivers participate by filling `xdp_metadata_ops`, `xsk_tx_metadata_ops`, `queue_mgmt_ops`, and `stat_ops`.
- Risks: correctness depends on subtle lock/continuation invariants (`ctx->napi_id`, `ctx->rxq_idx`, sorted NAPI list, ops-compat locks); lease creation currently rejects mixing physical devices; several paths return `-EMSGSIZE` on partial netlink emission; reply construction sometimes ignores `nla_put_u32()` return after success-path assumptions.
- Study notes: read alongside `netdev_queues.c`, `netdev_rx_queue.c`, `page_pool_user.c`, and generated netlink policies to understand which attributes are mandatory, which operations require ops locking, and how queue leasing and DMA-buf bindings surface to user space.
