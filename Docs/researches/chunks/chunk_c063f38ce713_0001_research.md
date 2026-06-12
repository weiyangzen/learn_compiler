# Chunk Research: chunk_c063f38ce713_0001

Source path: `sources/linux/net/core/dev.c`  
Line range: 1-10246

## Scope and Role

This chunk contains the bulk of Linux's generic network-device core before the later XDP attach/unregister/statistics/allocation code. It establishes global packet-type registration, per-net device lookup tables, notifier chains, device open/close helpers, transmit queue selection and qdisc handoff, receive backlog/NAPI processing, generic XDP on skb receive, stacked-device adjacency graphs, offload extended stats, flag/MTU/MAC/carrier changes, and the first XDP state helpers.

The chunk is central plumbing for `struct net_device` and `struct sk_buff`. Most exported APIs are thin but lock-sensitive wrappers around per-device `netdev_ops`, per-net namespace lists, RCU-protected protocol handler lists, per-CPU `softnet_data`, qdisc state, and notifier chains.

## APIs and Exports

Major exported groups visible in this chunk:

- Packet protocol registration: `dev_add_pack()`, `__dev_remove_pack()`, `dev_remove_pack()`, backed by `ptype_base`, per-net/per-device `ptype_all`, and `ptype_specific` lists under `ptype_lock` plus RCU traversal.
- Device lookup and naming: `netdev_name_in_use()`, `__dev_get_by_name()`, `dev_get_by_name_rcu()`, `dev_get_by_name()`, `netdev_get_by_name()`, `__dev_get_by_index()`, `dev_get_by_index_rcu()`, `dev_get_by_index()`, `netdev_get_by_index()`, `netdev_get_by_index_lock()`, `netdev_xa_find_lock()`, `netdev_get_name()`, hardware-address lookup helpers, `dev_valid_name()`, `dev_alloc_name()`, `netif_change_name()`, alias setters/getters.
- Device lifecycle notifications and state changes: `netdev_features_change()`, `netif_state_change()`, `__netdev_notify_peers()`, `netdev_notify_peers()`, `netif_open()`, `netif_close_many()`, `netif_close()`, `register_netdevice_notifier*()`, `unregister_netdevice_notifier*()`, `call_netdevice_notifiers*()`.
- Queue and offload setup: XPS APIs (`__netif_set_xps_queue()`, `netif_set_xps_queue()` when configured), traffic-class helpers (`netdev_reset_tc()`, `netdev_set_tc_queue()`, `netdev_set_num_tc()`, subordinate channel helpers), queue count setters, TSO limit helpers, default RSS queue count.
- TX data path: `__netif_schedule()`, `netif_schedule_queue()`, `netif_tx_wake_queue()`, `dev_kfree_skb_irq_reason()`, `dev_kfree_skb_any_reason()`, `netif_device_detach()`, `netif_device_attach()`, checksum/offload helpers (`skb_checksum_help()`, `skb_crc32c_csum_help()`, `netdev_rx_csum_fault()`, `passthru_features_check()`, `netif_skb_features()`, `skb_csum_hwoffload_help()`), `validate_xmit_skb_list()`, `dev_loopback_xmit()`, queue selection helpers (`dev_pick_tx_zero()`, `sk_tx_queue_get()`, `netdev_pick_tx()`), `__dev_queue_xmit()`, `__dev_direct_xmit()`.
- RX/NAPI path: RPS/RFS static keys and helpers, `__netif_rx()`, `netif_rx()`, receive handler registration, `netif_receive_skb_core()`, `netif_receive_skb()`, `netif_receive_skb_list()`, backlog flushing, NAPI scheduling/completion/busy-poll/threaded APIs (`__napi_schedule()`, `napi_schedule_prep()`, `__napi_schedule_irqoff()`, `napi_complete_done()`, `napi_busy_loop()`, `netif_threaded_enable()`, `netif_queue_set_napi()`, `netif_enable_cpu_rmap()`, `netif_set_affinity_auto()`, `netif_napi_set_irq_locked()`, `netif_napi_add_weight_locked()`, `napi_disable*()`, `napi_enable*()`, `__netif_napi_del_locked()`).
- Stacked-device graph APIs: upper/lower queries, walks, and link management including `netdev_has_upper_dev*()`, `netdev_master_upper_dev_get*()`, lower iterators, `netdev_walk_all_upper_dev_rcu()`, `netdev_walk_all_lower_dev*()`, `netdev_upper_dev_link()`, `netdev_master_upper_dev_link()`, `netdev_upper_dev_unlink()`, adjacency change prepare/commit/abort, bonding/lower-state notifications.
- User-visible device attributes and port helpers: promiscuity/allmulti/flags, `netif_get_flags()`, `netif_change_flags()`, MTU setters, TX queue length, group, MAC address notification/get/set, carrier change, physical port ID/name/parent ID, port-parent comparison, proto-down state and reason.
- XDP state opening: `generic_xdp_tx()`, `do_xdp_generic()`, `generic_xdp_install()`, `dev_xdp_mode()`, `dev_xdp_bpf_op()`, `dev_xdp_prog_count()`, and the declaration/start of `dev_xdp_sb_prog_count()` at the chunk boundary.

## Control Flow

Device registration data structures are maintained through `list_netdevice()` and `unlist_netdevice()`: a device is inserted into the per-net `dev_base_head`, name hash, index hash, alt-name hashes, and xarray `dev_by_index`; removal erases the xarray entry and unlinks the same RCU lists. These helpers increment `net->dev_base_seq` for lockless list-change detection.

Name changes flow through `netif_change_name()`: validate/allocate the target name under `netdev_rename_lock`, update `dev->name`, call `device_rename()`, refresh adjacency sysfs links, delete/reinsert the primary name node around `synchronize_net()`, and notify `NETDEV_CHANGENAME`. On notifier error it rolls back once by swapping old/new names and reissuing the rename path.

Opening a device goes through `netif_open()` into `__dev_open()`: check physical presence and runtime-resume parent if needed, disable netpoll polling, emit `NETDEV_PRE_UP`, set `__LINK_STATE_START`, validate address, call `ndo_open`, re-enable netpoll, then mark link up, set RX mode, activate qdiscs, and add device-address randomness. Closing batches through `netif_close_many()` and `__dev_close_many()`: emit `NETDEV_GOING_DOWN`, clear running state with a memory barrier, deactivate qdiscs, call `ndo_stop`, clear up state, re-enable netpoll, then emit `NETDEV_DOWN`.

Notifier registration uses both a global `netdev_chain` and per-net `net->netdev_chain`. New notifiers are replayed against already registered devices unless `dev_boot_phase` is active. Global registration takes `pernet_ops_rwsem` plus RTNL to avoid setup/cleanup races; per-net and dev-net variants lock the relevant net namespace and support device namespace movement via `move_netdevice_notifiers_dev_net()`.

The TX path in `__dev_queue_xmit()` resets MAC header, handles scheduler TX timestamps, initializes qdisc packet length/segment accounting, enters RCU-BH, runs cgroup priority and optional egress netfilter/TCX classifiers, drops or forces dst based on device flags, selects a TX queue through device `ndo_select_queue`, XPS, socket cache, or skb hash, and either enqueues to qdisc or directly calls the driver's `ndo_start_xmit` under the TX queue lock. Validation before hard xmit handles unreadable frags/devmem checks, VLAN push-in, socket-level validation, GSO segmentation, software checksum fallback, linearization, and xfrm validation.

The RX enqueue path `netif_rx_internal()` optionally picks a target CPU with RPS/RFS and then calls `enqueue_to_backlog()`. That helper rejects non-running devices, applies backlog and flow-limit drops, schedules backlog NAPI when the queue transitions from empty, appends the skb to `softnet_data.input_pkt_queue`, and saves queue-tail state for RFS ordering.

The receive processing path `netif_receive_skb_internal()` handles timestamp deferral, optional RPS redirect back to backlog, and then calls `__netif_receive_skb()`. The core receive loop resets headers, optionally runs generic XDP, strips VLAN tags, delivers taps, runs ingress TC/netfilter, invokes RX handlers, performs VLAN device lookup and `RX_HANDLER_ANOTHER` recursion, then dispatches to matching packet-type handlers with delayed delivery of the previous handler to minimize skb clones. List receive preserves ordering by grouping packets by final packet type and original device.

NAPI scheduling is split between softirq polling and threaded polling. `____napi_schedule()` either wakes a NAPI kthread when threaded state is active or appends the instance to the local `softnet_data.poll_list` and raises `NET_RX_SOFTIRQ`. `net_rx_action()` drains poll lists under budget/time limits, repolls exhausted NAPI instances, sends pending RPS IPIs, and clears `in_net_rx_action` only after checking for races with new scheduling.

Stacked-device linking runs through `__netdev_upper_dev_link()`: reject self-links, cycles, nesting overflow, duplicate upper links, and second master devices; emit `NETDEV_PRECHANGEUPPER`; insert reciprocal adjacency entries and sysfs links; emit `NETDEV_CHANGEUPPER`; update upper/lower depth metadata recursively. Unlinking performs the inverse and also updates depths. Prepare/commit/abort helpers temporarily mark existing adjacencies ignored while replacing lower devices.

Flag and MTU changes are two-phase where possible: `__dev_change_flags()` mutates allowed user-controlled bits, applies multicast mode, opens/closes on `IFF_UP`, synchronizes promiscuity/allmulti counters against global flags, and then `__dev_notify_flags()` emits rtnetlink and notifier events. `netif_set_mtu_ext()` validates bounds, emits `NETDEV_PRECHANGEMTU`, calls `ndo_change_mtu` or writes `dev->mtu`, emits `NETDEV_CHANGEMTU`, and rolls back on notifier failure.

## State and Synchronization

Important global/per-CPU state in this chunk:

- `ptype_lock`, `ptype_base[]`, per-net and per-device packet-type lists for protocol/tap dispatch.
- `napi_hash_lock`, `napi_hash`, and `napi_gen_id` for NAPI ID lookup and busy-poll support.
- `softnet_data` per CPU: backlog queues, process queues, poll lists, completion queues, qdisc output queues, RPS IPI lists, drop counters, and softirq bookkeeping.
- `system_page_pool` per CPU for generic XDP skb copy-on-write/data preparation.
- Static keys for backlog threads, ingress/egress queues, TC software action, timestamping, XPS, RPS/RFS, generic XDP, and TCX.
- Device-level state: `dev->flags`, `gflags`, `state` bits, queue counts, traffic-class maps, XPS maps, NAPI list/configs, `rx_handler`, adjacency lists, offload xstats pointer, XDP state array, proto-down fields, name nodes, and aliases.

Locking is highly context-specific: RTNL and per-net RTNL protect device list and notifier topology changes; RCU protects read-side lookup of devices, packet types, NAPI hash entries, rx handlers, and adjacency lists; per-device `netdev_lock`/ops-compat locks protect device instance state; per-queue spinlocks protect TX; qdisc locks or lockless qdisc seqlock/defer lists serialize qdisc enqueue/run; backlog helpers choose local IRQ disabling or `input_pkt_queue.lock` depending on PREEMPT_RT, RPS, and backlog-thread mode. Several APIs explicitly require RTNL, RCU, softirq, IRQ-off, or netdev locks.

Reference management uses `dev_hold()`/`dev_put()`, newer tracker-based `netdev_hold()`/`netdev_put()`, RCU callbacks for name and adjacency nodes, `bpf_prog_inc()`/`bpf_prog_put()` for XDP programs, and kthread lifecycle management for threaded NAPI.

## Dependencies and Integration Points

This chunk depends heavily on public networking headers and subsystems: `linux/netdevice.h`, `skbuff.h`, rtnetlink, qdisc/sch_generic, TC actions/classifiers, netfilter ingress/egress, XDP/BPF, XFRM, VLAN/MPLS/GSO/checksum helpers, page_pool/devmem support, RPS/RFS CPU maps, sysfs device model, devlink compatibility, audit, runtime PM, netpoll, tracepoints, and per-net namespace infrastructure.

Driver integration is primarily through `netdev_ops`: `ndo_open`, `ndo_stop`, `ndo_validate_addr`, `ndo_fill_metadata_dst`, `ndo_fill_forward_path`, `ndo_select_queue`, `ndo_features_check`, `ndo_start_xmit` via `netdev_start_xmit()`, `ndo_rx_flow_steer`, `ndo_bpf`, `ndo_change_rx_flags`, `ndo_change_mtu`, `ndo_set_mac_address`, `ndo_change_carrier`, `ndo_get_phys_port_id`, `ndo_get_phys_port_name`, `ndo_get_port_parent_id`, and `ndo_sk_get_lower_dev`.

User-space visibility comes through rtnetlink messages (`rtmsg_ifinfo()`), sysfs adjacency links, netdev notifier events, ethtool-related data-split checks in the XDP opening, audit records for promiscuous mode, and netlink extack messages for validation failures.

## Risks and Edge Cases

- Many helpers return raw device pointers without references and rely on RTNL or RCU. Misusing `__dev_get_*()` or RCU lookup results can race unregister/free paths.
- The rename path has a rollback loop involving `device_rename()`, notifier failure, adjacency sysfs link renaming, and RCU name-node replacement; partial rollback failure is logged but cannot fully restore all observers.
- Packet type handlers can mutate skbs; list ordering and delayed `pt_prev` delivery are deliberately arranged to avoid clone/copy-on-write corruption. Changing packet-type list ordering is high risk.
- TX validation has multiple drop paths that consume skb ownership. Callers of `__dev_queue_xmit()` cannot retry without holding a separate reference.
- Locking differs under PREEMPT_RT and backlog-thread mode. Backlog queue code uses different IRQ/spinlock combinations, so assumptions valid in non-RT softirq mode may be wrong on RT kernels.
- RPS/RFS preserves flow ordering with queue-tail snapshots and CPU liveness checks; changes to `rps_input_queue_head/tail` accounting can reorder flows or leak hardware flow filters.
- Generic XDP has semantic differences from native XDP: it bypasses qdisc/taps on XDP_TX, mutates skb head/tail/frags after BPF helpers, disables LRO/GRO_HW on install, and can starve qdisc traffic.
- NAPI state bits are a dense state machine. Races among threaded mode, busy poll, disable/enable, watchdog timers, and netpoll locks are controlled by atomic cmpxchg loops, barriers, and delayed kthread stop; small changes can deadlock, lose interrupts, or double-poll a NAPI.
- Adjacency graphs enforce no cycles and `MAX_NEST_DEV`; ignore flags during prepare/abort are subtle and required for replace operations. Sysfs link failures trigger rollback only at insertion time.
- Promiscuity and allmulti counters can overflow/wrap if misbalanced. The code treats zero after positive increment as overflow and logs warnings, but callers must pair increments/decrements correctly.
- MTU and TX queue length changes rely on notifier rollback. A notifier error after device mutation can require manual rollback, and not all downstream subsystems may be perfectly reversible.
- `netdev_offload_xstats_disable_all()` calls disable for L3 without checking enabled state in this chunk; callers must avoid using it on devices without enabled offload xstats or accept `-EALREADY` from the inner API if changed.

## Unresolved Cross-Chunk References

- The source file continues after line 10246. `dev_xdp_sb_prog_count()` starts at line 10246 but its body, export, and all later XDP attach/link/update logic are outside this chunk.
- XDP helpers referenced here but completed later include `dev_xdp_install()`, `dev_xdp_uninstall()`, `dev_xdp_attach()`, BPF link operations, `bpf_xdp_link_attach()`, and `dev_change_xdp_fd()`.
- Device registration/unregistration, allocation/freeing, feature reconciliation, stats, namespace movement, per-net initialization, default device cleanup, CPU hotplug, and `net_dev_init()` are declared or referenced in this chunk but implemented after the chunk boundary.
- Several callees are external to this file or outside this chunk: qdisc activation/deactivation/change helpers, `dev_set_rx_mode()`, `dev_activate()`, `dev_deactivate_many()`, `netdev_queue_update_kobjects()`, `net_rx_queue_update_kobjects()`, shaper helpers, TCX entry management, netfilter hook internals, BPF redirect internals, GRO internals, and devlink compatibility helpers.
- `dev_boot_phase` is checked here by notifier registration but its transition to post-boot occurs later in the file.
- `flush_backlogs_fallback` is declared here and allocated/initialized later.
- `net_unlink_list` and nested lockdep bookkeeping are populated here; later unregister/todo processing determines when pending nested-level synchronization is consumed.
