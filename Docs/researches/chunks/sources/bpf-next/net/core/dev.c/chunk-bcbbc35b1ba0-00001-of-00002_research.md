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
