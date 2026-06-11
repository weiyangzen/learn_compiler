## `sources/bpf-next/net/core/netdev-genl.c`
- Purpose: generic-netlink control plane for netdev management state, NAPI, queue metadata, queue stats, DMA-buf binding, and virtual RX queue leasing/creation; also emits multicast notifications on device and page-pool related state changes through `netdev_nl_family`.
- Important symbols: `netdev_nl_dev_fill()` serializes device XDP/XSK capability bits; `netdev_nl_napi_*` get/set/dump NAPI attributes; `netdev_nl_queue_*` exposes RX/TX queue metadata including lease and memory-provider state; `netdev_nl_qstats_get_dumpit()` exports queue/base stats via `stat_ops`; `netdev_nl_bind_rx_doit()` / `netdev_nl_bind_tx_doit()` bind DMA-bufs; `netdev_nl_queue_create_doit()` creates a virtual RX queue and leases a physical queue into it.
- Dependencies/config: heavy use of rtnetlink/netdev locking helpers, generated netlink policy/IDs from `netdev-genl-gen.h`, `devmem` DMA-buf helpers, XDP/XSK compile-time gates, and queue/stat callbacks hanging off `struct net_device`.
- Integration role: user space sees a structured ABI for advanced queue management, page-pool/memory-provider discovery, and device capability changes; drivers participate by filling `xdp_metadata_ops`, `xsk_tx_metadata_ops`, `queue_mgmt_ops`, and `stat_ops`.
- Risks: correctness depends on subtle lock/continuation invariants (`ctx->napi_id`, `ctx->rxq_idx`, sorted NAPI list, ops-compat locks); lease creation currently rejects mixing physical devices; several paths return `-EMSGSIZE` on partial netlink emission; reply construction sometimes ignores `nla_put_u32()` return after success-path assumptions.
- Study notes: read alongside `netdev_queues.c`, `netdev_rx_queue.c`, `page_pool_user.c`, and generated netlink policies to understand which attributes are mandatory, which operations require ops locking, and how queue leasing and DMA-buf bindings surface to user space.

## `sources/bpf-next/net/core/netdev_config.c`
- Purpose: computes effective RX queue configuration for a device/queue, combining driver defaults with runtime memory-provider overrides.
- Important symbols: `__netdev_queue_config()` zeroes `struct netdev_queue_config`, optionally calls `ndo_default_qcfg`, validates through `ndo_validate_qcfg`, then overrides `qcfg->rx_page_size` from `rxq->mp_params`; exported wrappers are `netdev_queue_config()` and `netdev_queue_config_validate()`.
- Dependencies/config: requires `dev->queue_mgmt_ops`; memory-provider override comes from `struct pp_memory_provider_params` on the RX queue.
- Integration role: central helper for drivers and reconfiguration code so queue restart logic sees a consistent derived config instead of raw user state.
- Risks: only `rx_page_size` is overridden here, so future memory-provider knobs must be added explicitly; validation may run twice with different effective config.
- Study notes: this file is small but pivotal for `netdev_rx_queue_reconfig()` in `netdev_rx_queue.c`.

## `sources/bpf-next/net/core/netdev_queues.c`
- Purpose: queue-management helpers around DMA-device lookup, queue creation eligibility, lease eligibility, and queue busy checks.
- Important symbols: `netdev_queue_get_dma_dev()` follows RX lease indirection to the physical queue and driver callback `ndo_queue_get_dma_dev`; `netdev_can_create_queue()` restricts creation to virtual devices with queue ops; `netdev_can_lease_queue()` restricts lease sources to present physical devices; `netdev_queue_busy()` blocks AF_XDP, leasing, or memory-provider conflicts.
- Dependencies/config: relies on `queue_mgmt_ops`, RX lease helpers from `netdev_rx_queue.h`, and AF_XDP pool queries from `xdp_sock_drv.h`.
- Integration role: shared policy layer used by netlink queue creation and DMA-buf binding paths.
- Risks: semantic dependence on “virtual device has no `dev.parent`” is simple but easy to misuse elsewhere; TX queues are treated as non-leasable by construction.
- Study notes: this is the policy companion to the mechanics implemented in `netdev_rx_queue.c` and surfaced by `netdev-genl.c`.

## `sources/bpf-next/net/core/netdev_rx_queue.c`
- Purpose: implements RX queue leasing, memory-provider attach/detach, and queue restart/reconfiguration.
- Important symbols: `netdev_rx_queue_lease()` / `netdev_rx_queue_unlease()` cross-link physical and virtual RX queues and hold a netdev reference; `__netif_get_rx_queue_lease()` resolves lease directionally; `netdev_rx_queue_reconfig()` allocates new queue memory, validates memory-provider compatibility, stops/restarts queues, and restores old state on failure; `netif_mp_open_rxq()` / `netif_mp_close_rxq()` manage memory-provider installs, including leased queues; `netif_rxq_cleanup_unlease()` tears down MP state when unleasing.
- Dependencies/config: depends on `queue_mgmt_ops` callbacks (`ndo_queue_stop/start/mem_alloc/mem_free`), page-pool provider validation, XDP/AF_XDP exclusions, and the virtual-vs-physical `dev.parent` convention.
- Integration role: core state transition engine behind netlink queue leasing and page-pool memory-provider workflows.
- Risks: recovery path after failed restart only `WARN`s and may leave the old RX queue unhealthy; MP install mutates `rxq->mp_params` before full reconfig completes and relies on rollback; lease traversal direction must stay consistent or callers get `NULL`/`WARN`s.
- Study notes: follow the two-layer pattern: public wrappers resolve lease/locking, private helpers mutate queue state on the physical queue.

## `sources/bpf-next/net/core/netevent.c`
- Purpose: minimal network-event notifier chain wrapper.
- Important symbols: `register_netevent_notifier()`, `unregister_netevent_notifier()`, `call_netevent_notifiers()`, backed by `ATOMIC_NOTIFIER_HEAD(netevent_notif_chain)`.
- Dependencies/config: standard kernel notifier framework only.
- Integration role: shared broadcast hook for netevent consumers elsewhere in the stack.
- Risks: atomic notifier context limits callback behavior; file itself adds no filtering or ordering semantics beyond notifier-chain rules.
- Study notes: this is infrastructure, not policy.

## `sources/bpf-next/net/core/netmem_priv.h`
- Purpose: low-level private helpers for `netmem_ref` metadata used by page-pool and net_iov-backed netmem.
- Important symbols: `netmem_get_pp_magic()`, `netmem_is_pp()`, `netmem_set_pp()`, `netmem_set_dma_addr()`, `netmem_get_dma_index()`, `netmem_set_dma_index()`.
- Dependencies/config: relies on `netmem_to_nmdesc()`, `NET_IOV`, `PP_DMA_INDEX_MASK/SHIFT`, and `PageNetpp`.
- Integration role: encapsulates storage of page-pool pointer, DMA address, and DMA index inside the shared netmem descriptor/page layout.
- Risks: comments explicitly note a fragile assumption that `struct page` and `net_iov` share the `page_type` offset; misuse on `net_iov` paths triggers `WARN_ON_ONCE`.
- Study notes: read this before `page_pool_priv.h` and `page_pool.c` to understand how metadata is encoded.

## `sources/bpf-next/net/core/netpoll.c`
- Purpose: low-level polling/transmit framework for netconsole, crash dump, and debugger traffic over a net device without normal stack assumptions.
- Important symbols: `netpoll_poll_dev()` drives `ndo_poll_controller` plus NAPI polling under `npinfo->dev_lock`; `__netpoll_send_skb()` performs locked transmit with retry/poll fallback and deferred queueing; `netpoll_send_udp()` builds raw Ethernet/IP/UDP frames; `__netpoll_setup()` / `netpoll_setup()` attach `struct netpoll_info` to a device; cleanup is split across `__netpoll_cleanup()`, `do_netpoll_cleanup()`, and `netpoll_cleanup()`.
- Dependencies/config: depends on device `ndo_netpoll_setup/cleanup`, NAPI ownership fields, workqueues, RCU, IPv4/IPv6 helpers, and carrier/IP auto-discovery.
- Integration role: provides an out-of-band network path usable when normal scheduling/memory conditions are bad.
- Risks: many paths assume IRQ-state and lock ordering discipline; transmit retry logic can defer indefinitely via workqueue if device stays busy; cleanup uses RCU/delayed-work subtleties to avoid use-after-free.
- Study notes: the local-IP overwrite guard `netpoll_local_ip_unset()` is a notable correctness point for IPv6-union handling.

## `sources/bpf-next/net/core/netprio_cgroup.c`
- Purpose: legacy cgroup `net_prio` controller mapping cgroup CSS IDs to per-netdevice priorities and propagating them to socket cgroup metadata.
- Important symbols: `extend_netdev_table()` resizes `dev->priomap`; `netprio_prio()` / `netprio_set_prio()` read/write effective priority; cgroup hooks `cgrp_css_alloc/online/free`, `net_prio_attach()`, and legacy files `prioidx` and `ifpriomap`; `netprio_device_event()` clears priomap on device unregister.
- Dependencies/config: cgroup legacy API, rtnl + RCU, socket/file iteration via `iterate_fd()`, and `sock_cgroup_set_prioidx()`.
- Integration role: gives administrators a per-cgroup, per-interface priority knob reflected into sockets.
- Risks: tied to `css->id` sizing (`NETPRIO_ID_MAX`); only `init_net` devices are iterated for inheritance and display; interface writes parse plain text and take rtnl.
- Study notes: behavior is largely table management plus notifier cleanup; no modern cgroup-v2 interface is visible here.

## `sources/bpf-next/net/core/of_net.c`
- Purpose: OF/device-tree helpers for PHY mode and MAC-address retrieval.
- Important symbols: `of_get_phy_mode()` parses `"phy-mode"` or `"phy-connection-type"` against `phy_modes()`; `of_get_mac_address_nvmem()` tries device-backed or direct OF nvmem cell `"mac-address"`; `of_get_mac_address()` checks DT properties in precedence order `"mac-address"`, `"local-mac-address"`, `"address"`, then nvmem; `of_get_ethdev_address()` writes the result into `dev->dev_addr`.
- Dependencies/config: OF/property APIs, PHY interface enums, nvmem consumer APIs, and Ethernet address validators.
- Integration role: standardizes board-description driven network device initialization.
- Risks: property `"address"` is historically ambiguous and only accepted if length and validity match; nvmem fallback requires correct platform-device or cell wiring.
- Study notes: precedence and zero-address rejection are the important semantics.

## `sources/bpf-next/net/core/page_pool.c`
- Purpose: main implementation of the page-pool allocator, including DMA mapping, fast/slow allocation caches, direct recycling, fragment allocation, memory-provider integration, stats, and deferred destruction.
- Important symbols: creation/init via `page_pool_create[_percpu]()` and `page_pool_init()`; allocation via `page_pool_alloc_netmems()` / `page_pool_alloc_frag_netmem()`; recycling via `page_pool_put_unrefed_netmem()`, `page_pool_put_netmem_bulk()`, ring/cache helpers, and DMA sync helpers; lifetime handling via `page_pool_destroy()`, `page_pool_release()`, `page_pool_scrub()`, and deferred `page_pool_release_retry()`; memory-provider hooks hang off `pool->mp_ops`.
- Dependencies/config: compile-time `CONFIG_PAGE_POOL_STATS`, `CONFIG_DMA_NEED_SYNC`, `CONFIG_PAGE_POOL`; XArray for DMA indices; ptr_ring; page-pool/user glue in `page_pool_user.c`; netdev RX queue MP state for unreadable-netmem support.
- Integration role: central fast-path memory allocator for RX/XDP-like networking, with optional user-visible IDs/stats and optional external memory-provider backends.
- Risks: many correctness assumptions hinge on context (`in_softirq()`, PREEMPT_RT differences, NAPI ownership); DMA index tracking failures warn and fall back; shutdown is intentionally deferred when inflight pages remain, so driver bugs can stall pool destruction.
- Study notes: mentally split into four concerns: init/config, allocation, recycle/return, and teardown. The MP path is guarded by `page_pool_mem_providers` static key and is stricter than the normal page path.

## `sources/bpf-next/net/core/page_pool_priv.h`
- Purpose: private declarations/helpers shared inside page-pool implementation files.
- Important symbols: exported `page_pools_lock`, list/unlist APIs, `page_pool_inflight()`, `page_pool_set_dma_addr_netmem()` compression helper for 32-bit arches with 64-bit DMA, and conditional declarations/stubs for `page_pool_set_pp_info()`, `page_pool_clear_pp_info()`, `page_pool_check_memory_provider()`.
- Dependencies/config: `CONFIG_PAGE_POOL` gates real implementations; includes `netmem_priv.h`.
- Integration role: small bridge between allocator core and user/netdev integration code.
- Risks: DMA-address compression assumes page alignment; callers must honor config stubs when page-pool support is disabled.
- Study notes: useful as the interface summary for `page_pool.c` and `page_pool_user.c`.

## `sources/bpf-next/net/core/page_pool_user.c`
- Purpose: user-visible page-pool registry, netlink query/notification support, and netdevice-unregister handling for visible/orphaned/invisible pool states.
- Important symbols: global `page_pools` XArray plus `page_pools_lock`; `netdev_nl_page_pool_get_do()` / `_dump()` generic lookup/dump helpers; `page_pool_nl_fill()` and `page_pool_nl_stats_fill()` serialize identity, ifindex, NAPI ID, inflight memory, detach time, stats, and memory-provider-specific netlink payload; `page_pool_list()`, `page_pool_detached()`, `page_pool_unlist()` maintain registry and emit notifications; unregister helpers move pools to loopback or wipe them.
- Dependencies/config: generic netlink family/attrs from `netdev-genl-gen.h`, page-pool stats APIs, rtnl + mutex ordering, and device-local `page_pools` hlist.
- Integration role: converts internal page pools into stable-ish user-space objects addressable by ID and observable across device lifetime transitions.
- Risks: visibility semantics are nuanced; access checks are namespace-based and require pools to remain hashed; unregister path rehomes pools onto loopback to preserve observability until final detach.
- Study notes: read the state model comment at the top first; it explains why loopback is used as an orphan container.

## `sources/bpf-next/net/core/pktgen.c`
- Purpose: kernel packet-generator module exposing `/proc/net/pktgen` control files, per-CPU worker threads, and configurable packet crafting/transmission for performance testing.
- Important symbols: config lives in `struct pktgen_dev`; control files `pgctrl`, per-thread proc entries, and per-device proc entries parse commands in `pgctrl_write()`, `pktgen_thread_write()`, `pktgen_if_write()`; packet assembly is in `fill_packet_ipv4()` / `_ipv6()` plus `pktgen_finalize_skb()`; runtime loop is `pktgen_thread_worker()` calling `pktgen_xmit()`; netns lifecycle uses `pg_net_ops`.
- Dependencies/config: per-net namespace registration, netdevice notifier, procfs, kthreads, IPv4/IPv6/MPLS/VLAN/XFRM helpers, and device features like `IFF_TX_SKB_SHARING`.
- Integration role: self-contained traffic-generation tool inside the kernel for exercising device TX paths, queue selection, cloning/bursting, ranges, IMIX, and optional receive injection.
- Risks: procfs text parser is large and stateful; many options are mutually constrained (`clone_skb`, `burst`, IMIX, `F_SHARED`, xmit mode); worker/device removal relies on RCU plus thread control flags; performance-oriented sharing paths carefully manipulate skb refcounts and can be subtle.
- Study notes: useful reading order is config parsing -> `pktgen_setup_inject()` -> `mod_cur_headers()` -> `fill_packet_*()` -> `pktgen_xmit()` -> thread/netns lifecycle.

## `sources/bpf-next/net/core/ptp_classifier.c`
- Purpose: packet classifier for PTP traffic using a prebuilt classic-BPF program, plus helpers to parse PTP headers from classified packets.
- Important symbols: `ptp_classify_raw()` runs `ptp_insns`; `ptp_parse_header()` computes the PTP header pointer based on `PTP_CLASS_*` bits and validates packet bounds; `ptp_msg_is_sync()` checks for `PTP_MSGTYPE_SYNC`; `ptp_classifier_init()` builds the BPF program from the embedded `sock_filter` array.
- Dependencies/config: `bpf_prog_create/run`, `struct sk_buff`, VLAN/IP/UDP/PTP header layout constants.
- Integration role: fast classifier for hardware timestamping/PTP consumers that need to recognize event messages across Ethernet, VLAN, IPv4, and IPv6 encapsulations.
- Risks: offset math assumes fixed IPv6 header length and no IPv6 extension headers; raw pointer bounds check is only against linear data extent visible in `skb->data + skb->len`.
- Study notes: the comment block is effectively the source of truth for the BPF program logic and easier to audit than the instruction array.
