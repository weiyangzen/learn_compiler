## `sources/bpf-next/net/bridge/br_netlink.c`
- Purpose: main `AF_BRIDGE` rtnetlink control plane for bridge devices and bridge ports. It sizes, serializes, validates, applies, and notifies link/port/VLAN/MST/MRP/CFM state, and also exposes bridge link xstats.
- Important symbols/config: `br_fill_ifinfo()`, `br_setlink()`, `br_dellink()`, `br_getlink()`, `br_afspec()`, `br_setport()`, `br_fill_info()`, `br_fill_linkxstats()`, `br_port_policy`, `br_policy`, `br_link_ops`, `br_af_ops`. Feature gates materially change behavior: `CONFIG_BRIDGE_VLAN_FILTERING`, `CONFIG_BRIDGE_IGMP_SNOOPING`, `CONFIG_BRIDGE_NETFILTER`, `CONFIG_BRIDGE_CFM`, `CONFIG_BRIDGE_MRP`.
- Dependencies/integration/risk notes: tightly coupled to `br_private*.h` helpers plus `br_vlan_*`, `br_mst_*`, `br_mrp_*`, `br_cfm_*`, `br_switchdev_set_port_flag()`, and rtnetlink registration. Size/accounting bugs in `br_nlmsg_size()` and nested attribute builders are treated as kernel bugs (`WARN_ON(err == -EMSGSIZE)`), and the file mixes RTNL, bridge spinlocks, and RCU in ways that are easy to break if attribute flow or notification timing changes.

## `sources/bpf-next/net/bridge/br_netlink_tunnel.c`
- Purpose: netlink encode/decode and update path for per-VLAN tunnel metadata on bridge ports, including compressed range representation for sequential VLAN/tunnel-ID mappings.
- Important symbols/config: `vlan_tunid_inrange()`, `br_get_vlan_tunnel_info_size()`, `br_fill_vlan_tunnel_info()`, `br_parse_vlan_tunnel_info()`, `br_process_vlan_tunnel_info()`, and `vlan_tunnel_policy`. Range handling is driven by `BRIDGE_VLAN_INFO_RANGE_BEGIN/END`.
- Dependencies/integration/risk notes: called from `br_netlink.c` AF_SPEC processing and backed by `nbp_vlan_tunnel_info_add/delete()` plus `br_vlan_notify()`. The range contract is strict: end VID and tunnel ID must advance in lockstep, and notification coalescing in `__vlan_tunnel_handle_range()` makes correctness depend on both mutation result and current VLAN lookup state.

## `sources/bpf-next/net/bridge/br_nf_core.c`
- Purpose: provides the minimal fake `dst`/`rtable` objects bridge netfilter code needs so bridged packets can satisfy IP/netfilter expectations without normal routing state.
- Important symbols/config: `fake_dst_ops`, `br_netfilter_rtable_init()`, `br_nf_core_init()`, `br_nf_core_fini()`. The fake ops implement only stub behavior plus MTU reporting.
- Dependencies/integration/risk notes: used only when bridge netfilter support is built (`br_private.h` gates it with `CONFIG_BRIDGE_NETFILTER`). The implementation is intentionally skeletal; if a future netfilter path expects richer route semantics, this file is a likely fault line.

## `sources/bpf-next/net/bridge/br_private.h`
- Purpose: central private bridge header defining core data structures, flags, inline helpers, and subsystem interfaces for FDB, VLAN, multicast, STP, switchdev, netfilter, MRP, CFM, sysfs, and forwarding.
- Important symbols/config: `struct net_bridge`, `struct net_bridge_port`, `struct net_bridge_vlan`, `struct net_bridge_vlan_group`, `struct net_bridge_fdb_entry`, `struct br_input_skb_cb`, `enum net_bridge_opts`, plus helpers such as `br_vlan_should_use()`, `br_vlan_valid_range()`, `br_afspec_cmd_to_rtm()`, `br_opt_get()`, and the many `CONFIG_*` stubbed APIs.
- Dependencies/integration/risk notes: every file in this subset hangs off this header. Study the inline helpers before changing behavior: many invariants are encoded here rather than in call sites, especially around placeholder VLAN entries, lockless state access, multicast/VLAN feature stubs, and switchdev/netfilter compile-time fallbacks.

## `sources/bpf-next/net/bridge/br_private_cfm.h`
- Purpose: private declarations for bridge CFM support, including MEP creation/configuration, CCM config/TX control, and runtime status structures.
- Important symbols/config: `struct br_cfm_mep_create`, `struct br_cfm_mep_config`, `struct br_cfm_cc_config`, `struct br_cfm_cc_ccm_tx_info`, `struct br_cfm_mep_status`, `struct br_cfm_cc_peer_status`, `struct br_cfm_mep`, `struct br_cfm_peer_mep`, and the `br_cfm_*` API set.
- Dependencies/integration/risk notes: tied to `uapi/linux/cfm_bridge.h` and consumed indirectly by `br_netlink.c` via config/status fill/count helpers. The exposed structs show asynchronous lifetime and state propagation through `delayed_work`, RCU, and per-peer lists, so concurrency and ownership are the main study points.

## `sources/bpf-next/net/bridge/br_private_mcast_eht.h`
- Purpose: defines multicast Explicit Host Tracking private structures and small helpers used by IGMP/MLD snooping code.
- Important symbols/config: `BR_MCAST_DEFAULT_EHT_HOSTS_LIMIT`, `union net_bridge_eht_addr`, `struct net_bridge_group_eht_host`, `struct net_bridge_group_eht_set_entry`, `struct net_bridge_group_eht_set`, and helpers like `br_multicast_eht_hosts_over_limit()` / `_inc()` / `_dec()`.
- Dependencies/integration/risk notes: active only under `CONFIG_BRIDGE_IGMP_SNOOPING`; `br_netlink.c` exposes per-port host limit/count attrs that reflect this state. The RB-tree plus timer-based structures imply nontrivial lifetime management, and the fast-leave deletion heuristic depends on EHT trees being accurate.

## `sources/bpf-next/net/bridge/br_private_mrp.h`
- Purpose: private MRP state, switchdev integration API, and protocol header definitions for bridge MRP support.
- Important symbols/config: `struct br_mrp`, `enum br_mrp_hw_support`, `br_mrp_*` core APIs, `br_mrp_switchdev_*` APIs, and packed protocol headers such as `br_mrp_common_hdr`, `br_mrp_ring_test_hdr`, and `br_mrp_in_test_hdr`.
- Dependencies/integration/risk notes: bound to `uapi/linux/mrp_bridge.h` and surfaced in `br_netlink.c` via `br_mrp_parse()` / `br_mrp_fill_info()`. The explicit `NONE/SW/HW` offload model signals split control between software and hardware; that boundary is the key place to study when debugging state divergence.

## `sources/bpf-next/net/bridge/br_private_stp.h`
- Purpose: STP-private constants, BPDU representation, and internal STP function declarations.
- Important symbols/config: timer/path bounds (`BR_MIN_*`, `BR_MAX_*`, `BR_MIN_PATH_COST`, `BR_MAX_PATH_COST`), `struct br_config_bpdu`, and `br_is_designated_port()`.
- Dependencies/integration/risk notes: consumed throughout `br_stp*.c` and in netlink/sysfs reporting. The code relies on raw `memcmp()` over `bridge_id` layout for ordering decisions, so the structure layout itself is part of the logic.

## `sources/bpf-next/net/bridge/br_private_tunnel.h`
- Purpose: small private interface for VLAN tunnel metadata handling.
- Important symbols/config: `struct vtunnel_info`, the netlink helpers (`br_parse_vlan_tunnel_info()`, `br_process_vlan_tunnel_info()`, `br_fill_vlan_tunnel_info()`, `br_get_vlan_tunnel_info_size()`), and VLAN-filtering-only tunnel mutation hooks.
- Dependencies/integration/risk notes: bridges `br_netlink.c`, `br_netlink_tunnel.c`, and the unseen VLAN-tunnel implementation. The disabled-feature stubs mostly no-op, so callers depend on higher-level capability checks rather than strong failures here.

## `sources/bpf-next/net/bridge/br_stp.c`
- Purpose: core STP state machine and bridge logic: root/designated port selection, BPDU reaction, topology change handling, carrier decisions, and STP timer/ageing parameter updates.
- Important symbols/config: `br_set_state()`, `br_root_selection()`, `br_designated_port_selection()`, `br_transmit_config()`, `br_received_config_bpdu()`, `br_received_tcn_bpdu()`, `br_port_state_selection()`, `br_set_hello_time()`, `br_set_max_age()`, `br_set_ageing_time()`, `br_set_forward_delay()`, `__br_set_topology_change()`.
- Dependencies/integration/risk notes: integrates with switchdev offload (`switchdev_port_attr_set()`), MST (`br_mst_set_state()`), multicast port enable/disable, FDB ageing, and netlink notifications. Most helpers require the bridge lock, and state changes have side effects far beyond STP itself, especially on ageing time and link carrier.

## `sources/bpf-next/net/bridge/br_stp_bpdu.c`
- Purpose: emits and parses STP BPDUs over LLC, connecting wire-format frames to the internal STP state machine.
- Important symbols/config: `br_send_bpdu()`, `br_send_config_bpdu()`, `br_send_tcn_bpdu()`, `br_stp_rcv()`, `br_set_ticks()`, `br_get_ticks()`, and constants `STP_HZ` / `LLC_RESERVE`.
- Dependencies/integration/risk notes: depends on LLC helpers, bridge netfilter output hook (`NF_HOOK(NF_BR_LOCAL_OUT)`), port lookup via `br_port_get_check_rcu()`, and callbacks into `br_received_config_bpdu()` / `br_received_tcn_bpdu()`. Manual byte packing/parsing makes this file binary-format sensitive; BPDU-guard behavior is also enforced here on receive.

## `sources/bpf-next/net/bridge/br_stp_if.c`
- Purpose: STP interface/control glue for enabling or disabling bridge/port STP, interacting with the optional userspace `bridge-stp` helper, and recalculating bridge/port identifiers and priorities.
- Important symbols/config: `br_init_port()`, `br_stp_enable_bridge()`, `br_stp_disable_bridge()`, `br_stp_enable_port()`, `br_stp_disable_port()`, `br_stp_set_enabled()`, `br_stp_change_bridge_id()`, `br_stp_recalculate_bridge_id()`, `br_stp_set_bridge_priority()`, `br_stp_set_port_priority()`, `br_stp_set_path_cost()`, `BR_STP_PROG`.
- Dependencies/integration/risk notes: couples STP mode transitions to FDB cleanup, multicast disable, offloaded ageing time, and netlink notifications. AUTO mode can switch ownership from kernel STP to a userspace helper, so debugging state requires knowing which controller is active.

## `sources/bpf-next/net/bridge/br_stp_timer.c`
- Purpose: timer callbacks for periodic BPDU generation and STP state progression or expiry.
- Important symbols/config: `br_hello_timer_expired()`, `br_message_age_timer_expired()`, `br_forward_delay_timer_expired()`, `br_tcn_timer_expired()`, `br_topology_change_timer_expired()`, `br_hold_timer_expired()`, `br_stp_timer_init()`, `br_stp_port_timer_init()`, `br_timer_value()`.
- Dependencies/integration/risk notes: depends on bridge-lock-protected STP helpers and emits `br_ifinfo_notify()` during port state transitions. The forward-delay callback is the key asynchronous path for `LISTENING -> LEARNING -> FORWARDING`, while message-age expiry can force bridge role recalculation.

## `sources/bpf-next/net/bridge/br_switchdev.c`
- Purpose: switchdev bridge integration layer for offloaded port flags, FDB/VLAN/MDB replay, hardware-domain assignment, and TX-forwarding-offload skb bookkeeping.
- Important symbols/config: `br_switchdev_set_port_flag()`, `br_switchdev_fdb_notify()`, `br_switchdev_port_vlan_add()/del()`, `br_switchdev_port_offload()`, `br_switchdev_port_unoffload()`, `br_switchdev_port_replay()`, `nbp_switchdev_allowed_egress()`, the `hwdom` assignment helpers, and static key `br_switchdev_tx_fwd_offload`.
- Dependencies/integration/risk notes: sits between bridge core data structures and switchdev notifier/object APIs, with MDB replay additionally depending on multicast state and `multicast_lock`. The replay paths are subtle because they coordinate RTNL, RCU, deferred switchdev queues, and per-port offload reference counting.

## `sources/bpf-next/net/bridge/br_sysfs_br.c`
- Purpose: legacy sysfs exposure for bridge-wide knobs, status, timers, and binary FDB export.
- Important symbols/config: `store_bridge_parm()`, many `DEVICE_ATTR_*` bridge attributes, `brforward_read()`, `bridge_group`, `bridge_forward`, `br_sysfs_addbr()`, `br_sysfs_delbr()`. The file explicitly states new options should be added via netlink, not sysfs.
- Dependencies/integration/risk notes: reuses the same core setters as netlink (`br_set_*`, `br_stp_set_enabled()`, `br_vlan_*`, `br_multicast_*`, `br_boolopt_toggle()`), and runs under RTNL with capability checks. Extack strings are logged to kernel messages rather than returned as structured netlink feedback, so observability differs from the rtnetlink path.

## `sources/bpf-next/net/bridge/br_sysfs_if.c`
- Purpose: legacy sysfs layer for per-port bridge settings and readouts.
- Important symbols/config: custom `struct brport_attribute`, `store_flag()`, per-attribute show/store handlers, `brport_sysfs_ops`, `br_sysfs_addif()`, `br_sysfs_renameif()`, and the flag-backed `BRPORT_ATTR_FLAG(...)` declarations.
- Dependencies/integration/risk notes: mutators call into the same bridge core used by netlink, notably `br_switchdev_set_port_flag()`, `br_stp_set_*()`, `br_multicast_set_port_router()`, `br_fdb_delete_by_port()`, and `nbp_backup_change()`. Writes happen under RTNL and bridge lock, then trigger `RTM_NEWLINK` notifications, so sysfs remains a compatibility control plane layered on top of netlink-visible state.
