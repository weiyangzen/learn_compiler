# Research: sources/bpf-next/net/core/dev.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/net/core/dev.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/net/core/dev.c/chunk-bcbbc35b1ba0-00001-of-00002_research.md` |
| 2 | 262144-346297 | `Docs/researches/chunks/sources/bpf-next/net/core/dev.c/chunk-bcbbc35b1ba0-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-bcbbc35b1ba0-00001-of-00002`

## `sources/bpf-next/net/core/dev.c`

Partial view of Linux networking core device support. This chunk covers major netdev lifecycle, lookup, notifier, transmit, receive, NAPI, RPS/RFS, XPS, XDP generic, traffic-control ingress/egress, adjacency graph, and device flag/configuration handling.

**Purpose**

This file is the central implementation for protocol-independent `struct net_device` operations. It manages device registration lists and name/index lookup, packet handler registration, netdevice notifier dispatch, TX queue selection and qdisc enqueue/direct transmit, RX backlog processing, NAPI scheduling/threading, generic XDP, software TC ingress/egress hooks, upper/lower device relationships, and common device settings such as flags, MTU, MAC address, promiscuity, queue counts, TSO/GSO limits, and offload statistics.

**Important Symbols And Configuration**

Global/shared state visible here includes:

- `ptype_base[]`, `ptype_lock`: protocol packet handler hash/list state used by `dev_add_pack()` / `dev_remove_pack()`.
- `softnet_data`: per-CPU networking queues and softirq state, exported per-CPU.
- `system_page_pool`: per-CPU page-pool support for generic XDP skb preparation.
- `netdev_chain`: global raw notifier chain for netdev events.
- `napi_hash`, `napi_gen_id`, `napi_hash_lock`: global NAPI ID lookup table.
- `netdev_rename_lock`: seqlock protecting lockless name copies during rename.
- static keys: backlog threading, ingress/egress enablement, TC software enablement, timestamping, generic XDP, XPS/RPS-related keys.

Key exported APIs include:

- Device lookup/name: `dev_get_by_name_rcu()`, `dev_get_by_name()`, `netdev_get_by_name()`, `dev_get_by_index_rcu()`, `netdev_get_by_index()`, `netdev_get_name()`, `dev_valid_name()`, `dev_alloc_name()`.
- Packet handlers: `dev_add_pack()`, `__dev_remove_pack()`, `dev_remove_pack()`.
- Device state: `netif_open()`, `netif_close()`, `netif_close_many()`, `netif_device_attach()`, `netif_device_detach()`, `netif_change_flags()`, `netif_set_mtu()`, `netif_set_mac_address()`.
- TX path: `__dev_queue_xmit()`, `dev_hard_start_xmit()`, `validate_xmit_skb_list()`, `netdev_pick_tx()`, `netdev_core_pick_tx()`, `__dev_direct_xmit()`.
- RX path: `netif_rx()`, `__netif_rx()`, `netif_receive_skb()`, `netif_receive_skb_core()`, `netif_receive_skb_list()`.
- NAPI: `__napi_schedule()`, `__napi_schedule_irqoff()`, `napi_schedule_prep()`, `napi_complete_done()`, `napi_enable()`, `napi_disable()`, `netif_napi_add_weight_locked()`, `__netif_napi_del_locked()`.
- XDP/TC: `do_xdp_generic()`, `bpf_prog_run_generic_xdp()`, `generic_xdp_tx()`, `tcx_run()` paths under `CONFIG_NET_XGRESS`.
- Topology: `netdev_upper_dev_link()`, `netdev_master_upper_dev_link()`, `netdev_upper_dev_unlink()`, lower/upper traversal helpers.
- Queue/offload config: `netif_set_real_num_tx_queues()`, `netif_set_real_num_rx_queues()`, `netdev_set_num_tc()`, `netdev_set_tc_queue()`, `netif_set_xps_queue()`, `netif_set_tso_max_size()`, `netif_set_tso_max_segs()`.

Configuration gates heavily shape behavior: `CONFIG_PREEMPT_RT`, `CONFIG_RPS`, `CONFIG_RFS_ACCEL`, `CONFIG_XPS`, `CONFIG_NET_INGRESS`, `CONFIG_NET_EGRESS`, `CONFIG_NET_XGRESS`, `CONFIG_NET_CLS_ACT`, `CONFIG_NET_RX_BUSY_POLL`, `CONFIG_NET_CRC32C`, `CONFIG_NET_MPLS_GSO`, `CONFIG_LOCKDEP`, `CONFIG_NETPOLL`, and `CONFIG_BUG`.

**Dependencies And Integration Role**

This code integrates with nearly all kernel networking subsystems visible in includes: net namespaces, rtnetlink, qdisc/sch, TC classifier/action, XDP/BPF, GRO, XFRM, VLAN, DSA, devlink, page pool/devmem, netfilter ingress/egress, audit, CPU affinity/rmap, PM runtime, and sysfs.

The TX path flows roughly through `__dev_queue_xmit()` into egress hooks, queue selection, qdisc enqueue/direct transmit, validation/offload fallback, then `netdev_start_xmit()`. The RX path flows through `netif_rx()` backlog enqueue or `netif_receive_skb()` direct processing, with RPS/RFS CPU steering, generic XDP, VLAN handling, taps, TC/netfilter ingress, rx handlers, and final protocol delivery via `packet_type` callbacks.

The notifier functions are a central integration mechanism: subsystems register global or per-netns notifier blocks and receive synthesized register/up/down/unregister events plus live events such as MTU, address, feature, upper/lower, offload stats, and XDP feature changes.

**Risks And Sharp Edges**

Concurrency is the dominant risk. The file mixes RTNL/netdev locks, RCU, per-CPU state, local IRQ/BH disabling, spinlocks, seqlocks, hrtimers, kthreads, static keys, and softirq execution. Many helpers require a specific context: RTNL held, RCU held, IRQs disabled, BH disabled, or netdev instance lock held.

Reference lifetime is subtle. Lookup helpers split into non-refcounted RCU/RTNL variants, legacy refcounted variants, tracker-aware variants, and lock-taking variants. Misusing `dev_hold()`/`dev_put()` or `netdev_tracker_alloc()` paths can cause UAFs or leaks.

Packet ownership is often consumed unconditionally. `__dev_queue_xmit()`, RX delivery, XDP actions, TC actions, and qdisc enqueue/drop paths may free, consume, redirect, or retain `skb`s. Retry logic must account for that.

Offload validation is security- and correctness-sensitive. `skb_checksum_help()`, GSO checks, unreadable/devmem skb handling, SCTP CRC fallback, VLAN insertion, highmem checks, and XDP skb mutation all protect assumptions before hardware or protocol handoff.

Generic XDP intentionally bypasses qdisc and taps on TX to match driver XDP behavior. The comment notes starvation/DDOS implications compared with in-driver XDP.

Upper/lower adjacency management maintains sysfs links, reference counts, master ordering, loop prevention, nesting depth, and notifier rollback. Failed notifier or sysfs operations can trigger rollback paths; level updates and lockdep nested state depend on correct traversal.

**Study Notes**

Read this file by data path first: `__dev_queue_xmit()` for TX, `__netif_receive_skb_core()` for RX, then the scheduling infrastructure around `net_tx_action()` / `net_rx_action()` / `process_backlog()`.

For BPF/XDP relevance, focus on `generic_xdp_install()`, `do_xdp_generic()`, `netif_receive_generic_xdp()`, `bpf_prog_run_generic_xdp()`, `generic_xdp_tx()`, plus TCX ingress/egress helpers `sch_handle_ingress()` and `sch_handle_egress()`.

For device lifecycle, study `list_netdevice()` / `unlist_netdevice()` here together with later registration code not visible in this chunk. This chunk shows lookup tables, names, altnames, notifier replay, open/close, and NAPI add/enable/disable, but the file is truncated before the end of XDP state handling and before later registration/unregistration implementation.

### Chunk 2: `chunk-bcbbc35b1ba0-00002-of-00002`

## `sources/bpf-next/net/core/dev.c`

This chunk covers major netdevice lifecycle, XDP attachment, feature negotiation, queue/stat allocation, namespace migration, unregister teardown, per-net initialization, and boot-time network core initialization.

Purpose:
- Manages XDP program/link installation on `struct net_device`.
- Allocates, registers, unregisters, frees, and migrates network devices.
- Recomputes device feature masks and propagates feature constraints through stacked devices.
- Provides helpers for device statistics, queue allocation, operstate transfer, logging, and per-net namespace setup.
- Initializes core networking state during `subsys_initcall(net_dev_init)`.

Important symbols and behavior:
- XDP:
  - `netif_xdp_propagate()` forwards `netdev_bpf` commands to driver `ndo_bpf`.
  - `dev_xdp_install()` installs/removes XDP programs through driver BPF ops and handles BPF refcount transfer.
  - `dev_xdp_attach()` validates flags, modes, upper-device conflicts, offload constraints, expected old program, and link-vs-prog exclusivity.
  - `bpf_xdp_link_attach()`, `bpf_xdp_link_release()`, `bpf_xdp_link_update()` implement BPF link lifecycle for XDP.
  - XDP attachment is blocked when TCP data split is enabled for non-frag-aware programs or when memory-provider RX queues exist.
- Feature management:
  - `netdev_fix_features()` enforces dependency rules among checksum, TSO, GSO, GRO_HW, LRO, TLS, RXFCS, and UDP L4 GSO features.
  - `__netdev_update_features()` calls driver fix/set hooks, syncs upper/lower constraints, and updates tunnel/VLAN offload state.
  - `netdev_compute_master_upper_features()` derives aggregate feature masks for stacked upper devices.
- Registration:
  - `register_netdevice()` validates names, initializes ethtool RSS state, calls driver `ndo_init`, reserves ifindex, normalizes feature masks, registers kobject, initializes scheduler/linkwatch, lists device, and emits notifiers/messages.
  - `register_netdev()` wraps it with RTNL locking.
  - `dev_index_reserve()` / `dev_index_release()` manage namespace-local ifindex allocation via `xarray`.
- Allocation/free:
  - `alloc_netdev_mqs()` allocates `struct net_device`, private area, refcounting, address lists, TX/RX queues, ethtool config, NAPI config, defaults, and netfilter hooks.
  - `free_netdev()` releases queues, config, ethtool state, ingress queue, addresses, NAPI, CPU maps, ref trackers, per-CPU stats, XDP bulk queue, PHY topology, and final device reference.
- Unregister:
  - `unregister_netdevice_many_notify()` closes running devices, unlists them, shuts down qdisc/TC/XDP/memory providers, sends unregister notifications, frees names/RSS contexts, uninitializes drivers, removes kobjects, and queues final cleanup.
  - `netdev_run_todo()` waits for references to drain before freeing.
  - `netdev_wait_allrefs_any()` rebroadcasts unregister notifications and emits emergency diagnostics if refs remain.
- Namespace movement:
  - `__dev_change_net_namespace()` validates destination namespace/name/ifindex, closes/unlists device, sends unregister semantics in old namespace, changes `dev_net`, renames if needed, updates kobject ownership/events, relists, and emits register/newlink notifications.
- Stats:
  - `netdev_stats_to_stats64()`, `dev_fetch_sw_netstats()`, `dev_fetch_dstats()`, `dev_get_tstats64()`, `dev_get_stats()` convert and aggregate legacy, per-CPU, driver-provided, and core-drop statistics.
  - `netdev_core_stats_inc()` lazily allocates per-CPU core stats with `cmpxchg`.
- Init/exit:
  - `netdev_init()` initializes per-net device lists, name/index hashes, xarray, notifier chain.
  - `default_device_exit_batch()` moves eligible devices to `init_net` then unregisters remaining devices during netns teardown.
  - `net_dev_init()` initializes proc/kobject state, packet type lists, per-CPU `softnet_data`, page pools, backlog threads, loopback/default pernet devices, softirqs, CPU hotplug callback, and timestamping.

Dependencies visible in this chunk:
- Kernel networking core: `struct net_device`, RTNL locking, notifier chains, linkwatch, qdisc shutdown, VLAN/tunnel helpers.
- BPF/XDP: `struct bpf_prog`, `struct bpf_xdp_link`, `bpf_link_ops`, `bpf_prog_get_type_dev`, `bpf_prog_change_xdp`, XDP page pools.
- EtHTool/RSS: `struct ethtool_ops`, RSS contexts via `xarray`.
- RCU and synchronization: `synchronize_net()`, `rcu_barrier()`, `READ_ONCE`, `WRITE_ONCE`, per-CPU stats sync.
- CPU hotplug and softirq infrastructure: `softnet_data`, `NET_TX_SOFTIRQ`, `NET_RX_SOFTIRQ`, `smp_hotplug_thread`.
- Conditional configuration: `CONFIG_NET_NS`, `CONFIG_PCPU_DEV_REFCNT`, `CONFIG_BQL`, `CONFIG_PHYLIB`, `CONFIG_NET_CLS_ACT`, `CONFIG_PAGE_POOL`, `CONFIG_RPS`, `CONFIG_XFRM_OFFLOAD`, `CONFIG_LOCKDEP`, `CONFIG_NET_SCHED`, `CONFIG_XPS`.

Integration role:
- This is central kernel network-device plumbing. Drivers enter through `alloc_netdev*()`, set `netdev_ops`/features, then call `register_netdev()` or `register_netdevice()`.
- BPF/XDP userspace operations eventually converge here for attach, detach, update, and device teardown cleanup.
- Stacked devices depend on this code for feature propagation and operstate transfer.
- Network namespace teardown and migration rely on this code to preserve netdev invariants and emit correct notifier/rtnetlink/kobject events.
- Statistics consumers use these helpers to normalize driver and core accounting into `rtnl_link_stats64`.

Risks and sharp edges:
- Locking is critical: many paths assert RTNL and/or `netdev_ops` lock; misuse can race registration, teardown, XDP changes, or feature updates.
- XDP refcount handling is delicate because drivers assume program refs are already transferred; `dev_xdp_install()` compensates with `bpf_prog_inc()`.
- Feature updates have ordering-sensitive side effects for UDP tunnel and VLAN filter offloads because helper calls depend on `dev->features` timing.
- Unregister waits can hang indefinitely if external users leak netdev references; diagnostics are emitted after `netdev_unregister_timeout_secs`.
- Namespace movement deliberately keeps `NETREG_REGISTERED`, which affects notifier consumers that distinguish migration from full teardown.
- Allocation unwind paths are layered; new resources added to `alloc_netdev_mqs()` must be matched in `free_netdev()` or failure cleanup.
- `netdev_core_stats_inc()` silently drops increments if lazy per-CPU allocation fails.

Study notes:
- Trace the lifecycle in this order: `alloc_netdev_mqs()` → driver setup → `register_netdevice()` → runtime feature/XDP/stats operations → `unregister_netdevice_many_notify()` → `netdev_run_todo()` → `free_netdev()`.
- For XDP, study mode selection and conflict checks in `dev_xdp_attach()` before driver interaction in `dev_xdp_install()`.
- For feature logic, distinguish wanted features, driver-fixed features, core-fixed features, upper-device constraints, and lower-device propagation.
- For teardown, note the separation between immediate unregister work under RTNL and deferred final freeing after references drain.
- For ABI/tooling relevance, exported symbols in this chunk form stable in-kernel integration points for modules and drivers, while rtnetlink/kobject notifications are the user-visible side effects.
