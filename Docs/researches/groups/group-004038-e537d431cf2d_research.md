## `sources/bpf-next/net/bridge/br_fdb.c`
Purpose: bridge forwarding database (FDB) lifecycle, lookup, learning, aging, netlink export, and synchronization with switchdev and device unicast filters.

- Core storage is split between `br->fdb_hash_tbl` (`rhashtable`, keyed by `struct net_bridge_fdb_key`) and `br->fdb_list` (`hlist`) for traversal. `br_fdb_init`, `br_fdb_hash_init`, and `fdb_create` set up allocation and insertion.
- Entry state is encoded in `fdb->flags`; important transitions are handled by `has_expired`, `fdb_to_nud`, `fdb_add_entry`, `br_fdb_update`, `br_fdb_external_learn_add`, and `fdb_delete`. Aging depends on `hold_time(br)`, which switches between `forward_delay` and `ageing_time` during topology changes.
- Netlink integration is centered on `fdb_fill_info`, `fdb_notify`, `br_fdb_dump`, `br_fdb_get`, `br_fdb_add`, `br_fdb_delete`, and bulk flush via `br_fdb_delete_bulk`. The file validates `NDA_*` attributes and maps bridge flags to `NUD_*`, `NTF_*`, and `NFEA_*`.
- Local/static entries are tightly coupled to device address programming: `fdb_add_hw_addr`, `fdb_del_hw_addr`, `br_fdb_changeaddr`, `br_fdb_change_mac_address`, `br_fdb_toggle_local_vlan_0`, and per-VLAN helpers keep port unicast filters aligned with bridge-local MAC reachability.
- Integration role: ingress learning from [br_input.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_input.c), egress destination resolution for unicast forwarding, bridge/port add-remove flows from [br_if.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_if.c), and switchdev notifications for hardware offload.
- Risks/study notes: concurrency is subtle (`RCU` plus `hash_lock`, `READ_ONCE`/`WRITE_ONCE`); deletion during traversal relies on RCU-delayed free; `fdb_notify` assumes `fdb_nlmsg_size()` stays exact; `BR_FDB_DYNAMIC_LEARNED` accounting must stay balanced on every state transition.

## `sources/bpf-next/net/bridge/br_forward.c`
Purpose: packet egress path for bridge forwarding, including direct forwarding, flooding, multicast replication, VLAN egress handling, and bridge netfilter hooks.

- `should_deliver` is the main egress gate: it checks hairpin allowance, STP/MST forwarding state, VLAN egress policy, switchdev egress permission, and isolation.
- `__br_forward`, `br_forward_finish`, and `br_dev_queue_push_xmit` implement the actual send path. They restore Ethernet headers, handle VLAN/network header adjustments, clear fake routing state, set switchdev offload marks, and run `NF_BR_FORWARD` or `NF_BR_LOCAL_OUT` / `NF_BR_POST_ROUTING`.
- `br_forward` handles unicast-to-one-port delivery, including backup-port redirection when `to->backup_port` exists and the main destination link is down.
- Flooding paths are `br_flood` for generic unicast/multicast/broadcast flooding and `br_multicast_flood` for MDB-driven multicast fanout. `deliver_clone` and `maybe_deliver` use clone-last semantics to minimize copying.
- Integration role: consumes FDB/MDB decisions made upstream in [br_input.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_input.c); honors multicast state from [br_mdb.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_mdb.c); depends on VLAN/switchdev helpers from `br_private.h`.
- Risks/study notes: forwarding behavior is distributed across flags (`BR_FLOOD`, `BR_MCAST_FLOOD`, `BR_BCAST_FLOOD`, `BR_PROXYARP`, isolation, backup NHID); clone/error paths affect drop accounting; local-origin and netpoll branches bypass the normal forward hook sequence.

## `sources/bpf-next/net/bridge/br_if.c`
Purpose: bridge device and port lifecycle management, including port attach/detach, promiscuity/unicast-filter programming, MTU/headroom propagation, and bridge-device creation/deletion.

- `port_cost` derives STP path cost from link speed via ethtool, with legacy name-based fallbacks. `br_port_carrier_check` maps carrier changes into port STP enable/disable transitions.
- Promiscuity management is centralized in `br_port_set_promisc`, `br_port_clear_promisc`, and `br_manage_promisc`. Static FDB sync/unsync (`br_fdb_sync_static`, `br_fdb_unsync_static`) is used when ports can rely on unicast filtering instead of promiscuous receive.
- Port creation/destruction is split between `new_nbp`, `del_nbp`, `destroy_nbp_rcu`, and helpers like `nbp_update_port_count`, `nbp_backup_change`, and `nbp_backup_clear`. `del_nbp` tears down sysfs, STP, MRP/CFM, VLAN state, FDB entries, upper-device links, RX handlers, multicast state, and RCU lifetime.
- `br_add_if` is the main attach path: validates device type/ownership, creates `net_bridge_port`, registers RX handler, links upper device, updates promiscuity/headroom, inserts local FDB entries, initializes VLAN handling, and enables STP as needed. `br_del_if` is the inverse.
- Device-level orchestration includes `br_add_bridge`, `br_del_bridge`, `br_dev_delete`, `br_mtu_auto_adjust`, and `br_features_recompute`.
- Integration role: this file is the glue between bridge core state and the netdevice model; it triggers FDB maintenance in [br_fdb.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_fdb.c), multicast membership setup, MRP/MST teardown, sysfs, and notifications.
- Risks/study notes: attach error unwinding is long and order-sensitive; promiscuity decisions depend on `br->auto_cnt` and VLAN mode; headroom/MTU recomputation affects all ports; backup-port bookkeeping must remain symmetric across add/remove and redirection changes.

## `sources/bpf-next/net/bridge/br_input.c`
Purpose: bridge ingress receive path, from RX handler entry through VLAN/STP filtering, source learning, FDB/MDB lookup, flooding/forwarding decisions, proxy suppression, and local delivery.

- `br_handle_frame` is the RX handler. It rejects loopback and invalid source MACs, clears bridge skb control state, handles VLAN tunnel metadata, special-cases link-local MAC destinations, optionally dispatches protocol-specific handlers via `br_process_frame_type`, and then enters bridge prerouting.
- `nf_hook_bridge_pre` runs `NF_BR_PRE_ROUTING` manually when bridge netfilter is enabled; otherwise it calls `br_handle_frame_finish` directly.
- `br_handle_frame_finish` is the main decision engine: ingress VLAN admission via `br_allowed_ingress`, locked-port/MAB checks, switchdev frame marking, source learning via `br_fdb_update`, multicast classification and MDB lookup, proxy ARP/ND suppression, unicast FDB lookup, and finally `br_forward`, `br_flood`, or `br_multicast_flood`. Local delivery uses `br_pass_frame_up`.
- Special ingress learning for locally delivered reserved frames is handled by `__br_handle_local_finish` / `br_handle_local_finish`.
- Integration role: this file is the front door for normal software bridging. It depends on [br_fdb.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_fdb.c) for learning and lookup, [br_forward.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_forward.c) for egress, multicast code for MDB/router behavior, and bridge netfilter.
- Risks/study notes: behavior depends on several concurrent state machines at once (port STP/MST state, VLAN state, port lock/MAB, multicast snooping, proxy suppression); link-local destination handling intentionally bypasses normal forwarding in some cases; `BROPT_FDB_LOCAL_VLAN_0` adds a fallback lookup path only for local entries.

## `sources/bpf-next/net/bridge/br_ioctl.c`
Purpose: legacy bridge ioctl compatibility layer, including old `brctl`-style bridge/port/FDB operations and SIOC* dispatch.

- `get_bridge_ifindices`, `get_port_ifindices`, and `get_fdb_entries` expose bridge enumeration and legacy FDB dumping (`struct __fdb_entry`) to userspace.
- `br_dev_read_uargs` abstracts 32-bit compat vs native ioctl argument decoding for the deprecated `SIOCDEVPRIVATE` interface.
- `br_dev_siocdevprivate` handles legacy per-bridge commands such as add/del interface, get bridge info, get port list/info, set timing/STP/path-cost parameters, and dump FDB entries. It uses capability checks and mostly assumes `rtnl_lock` is already held by the caller.
- `old_deviceless` covers older device-less commands like get version, get bridges, add bridge, and delete bridge.
- `br_ioctl_stub` is the top-level dispatcher for `SIOCGIFBR`, `SIOCSIFBR`, `SIOCBRADDBR`, `SIOCBRDELBR`, `SIOCBRADDIF`, and `SIOCBRDELIF`; it normalizes `ifr_name`, acquires `rtnl_lock`, validates target devices, and forwards to bridge helpers.
- Integration role: thin control-plane wrapper over bridge core APIs in [br_if.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_if.c), [br_fdb.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_fdb.c), and STP configuration helpers.
- Risks/study notes: this is explicitly deprecated compatibility code; ABI details matter (`compat_ptr`, page-sized FDB copies, `struct __bridge_info`/`__port_info` layout); error reporting is older-style and less expressive than modern netlink `extack`.

## `sources/bpf-next/net/bridge/br_mdb.c`
Purpose: multicast database (MDB) control plane for bridge multicast snooping, including netlink dump/get/add/delete/flush, router-port export, and source-specific multicast state.

- Dump/export path: `br_rports_size`, `br_rports_fill_info`, `br_mdb_fill_info`, `br_mdb_dump`, `br_mdb_get_reply_alloc`, and `br_mdb_get_reply_fill` serialize MDB entries, per-port groups, source lists, timers, and router-port state into nested `MDBA_*` netlink attributes.
- Notification path: `br_mdb_notify`, `br_mdb_flag_change_notify`, and `br_rtr_notify` emit RTNL multicast updates and optionally switchdev notifications.
- Configuration parsing is layered: `br_mdb_config_init`, `br_mdb_config_attrs_init`, `br_mdb_config_src_list_init`, and `br_mdb_get_parse` validate nested `MDBE_ATTR_*` attributes, source address shape, filter mode, protocol, and VLAN context selection through `__br_mdb_choose_context`.
- Group mutation logic distinguishes host joins, `(*,G)`, and `(S,G)` paths. Key helpers are `br_mdb_add_group`, `br_mdb_add_group_star_g`, `br_mdb_add_group_sg`, `br_mdb_add_group_srcs`, replacement variants, `__br_mdb_add`, `__br_mdb_del`, `br_mdb_flush`, and `br_mdb_del_bulk`.
- Integration role: this is the userspace-facing multicast membership layer used by bridge snooping and by forwarding decisions in [br_forward.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_forward.c) and ingress classification in [br_input.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_input.c).
- Risks/study notes: state is split across bridge-wide MDB entries, per-port groups, per-source entries, and VLAN-scoped multicast contexts; lock coverage is important (`multicast_lock`, RCU during dump/fill); source-specific replication rules for `(*,G)` EXCLUDE vs `(S,G)` are non-trivial and worth tracing separately.

## `sources/bpf-next/net/bridge/br_mrp.c`
Purpose: software-side Media Redundancy Protocol (MRP) bridge support, including MRP instance lifecycle, test-frame generation/monitoring, frame classification, and ring/interconnect forwarding rules.

- Registers an `ETH_P_MRP` frame handler via `mrp_frame_type`; `br_mrp_process` routes MRP frames only for `BR_MRP_AWARE` ports.
- Instance management is handled by `br_mrp_add`, `br_mrp_del`, `br_mrp_port_del`, `br_mrp_find_*`, and `br_mrp_unique_ifindex`. Ports are assigned as primary, secondary, and optional interconnect ports and marked `BR_MRP_AWARE`.
- Software transmit path builds raw MRP frames with `br_mrp_skb_alloc`, `br_mrp_alloc_test_skb`, and `br_mrp_alloc_in_test_skb`. Periodic workqueues `br_mrp_test_work_expired` and `br_mrp_in_test_work_expired` generate ring and interconnect tests and detect loss conditions.
- Control operations include `br_mrp_set_port_state`, `br_mrp_set_port_role`, `br_mrp_set_ring_state`, `br_mrp_set_ring_role`, `br_mrp_start_test`, `br_mrp_set_in_state`, `br_mrp_set_in_role`, and `br_mrp_start_in_test`.
- Receive logic in `br_mrp_rcv` classifies ring vs interconnect frames and applies role/state-dependent forwarding or monitoring; helpers like `br_mrp_mrm_process`, `br_mrp_mra_process`, and `br_mrp_mim_process` update miss counters and trigger userspace-visible open/closed transitions.
- Integration role: extends the generic frame-type hook path from [br_input.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_input.c), uses [br_forward.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_forward.c) for selective replication, and delegates hardware offload policy to [br_mrp_switchdev.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_mrp_switchdev.c).
- Risks/study notes: forwarding policy is highly role-sensitive (`MRM`, `MRC`, `MRA`, `MIM`, `MIC`); teardown must cancel delayed work before clearing ports; many paths assume `rtnl_lock` or RCU; frame parsing is TLV-based and only partially consumed in-kernel, with non-test frames expected to be handled by userspace.

## `sources/bpf-next/net/bridge/br_mrp_netlink.c`
Purpose: netlink parser/serializer for bridge MRP configuration and status.

- Defines `nla_policy` tables for top-level `IFLA_BRIDGE_MRP_*` attributes and each nested object: instance, port state/role, ring state/role, test start, interconnect role/state, and interconnect test start.
- Parse helpers like `br_mrp_instance_parse`, `br_mrp_port_state_parse`, `br_mrp_ring_role_parse`, `br_mrp_start_test_parse`, and `br_mrp_in_role_parse` validate required fields, unpack typed attributes, and forward to the operational API in [br_mrp.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_mrp.c).
- `br_mrp_parse` is the main dispatcher. It also blocks MRP enablement when classic STP is active (`br->stp_enabled != BR_NO_STP`) and fixes up `br` from `p->br` for per-port requests.
- `br_mrp_fill_info` serializes active MRP instances back into nested `IFLA_BRIDGE_MRP_INFO*` attributes, including port ifindexes, ring/interconnect roles and states, and current test parameters.
- `br_mrp_ring_port_open` and `br_mrp_in_port_open` expose runtime loss-of-continuity state by toggling `BR_MRP_LOST_CONT` / `BR_MRP_LOST_IN_CONT` on bridge ports and emitting link-info notifications.
- Risks/study notes: validation is attribute-centric and direct; the file assumes callers already selected the correct bridge/port object; error text is carried through `extack`, so attribute naming and required-field coverage are part of the ABI.

## `sources/bpf-next/net/bridge/br_mrp_switchdev.c`
Purpose: bridge-to-switchdev adapter for MRP offload, with fallback classification between full hardware offload, software backup, and unsupported.

- `br_mrp_switchdev_port_obj` is the core helper: it adds or deletes `switchdev_obj` instances on `br->dev` and maps results to `BR_MRP_HW`, `BR_MRP_SW`, or `BR_MRP_NONE`.
- Object-level wrappers cover MRP instance create/delete and role/state/test control: `br_mrp_switchdev_add`, `br_mrp_switchdev_del`, `br_mrp_switchdev_set_ring_role`, `br_mrp_switchdev_send_ring_test`, `br_mrp_switchdev_set_ring_state`, `br_mrp_switchdev_set_in_role`, `br_mrp_switchdev_send_in_test`, and `br_mrp_switchdev_set_in_state`.
- Port-level wrappers `br_mrp_port_switchdev_set_state` and `br_mrp_port_switchdev_set_role` map bridge MRP changes to switchdev attributes (`SWITCHDEV_ATTR_ID_PORT_STP_STATE`, `SWITCHDEV_ATTR_ID_MRP_PORT_ROLE`).
- Integration role: pure hardware-offload boundary used by [br_mrp.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_mrp.c). If `CONFIG_NET_SWITCHDEV` is off, most operations return software fallback or no-op.
- Risks/study notes: offload semantics depend on drivers recognizing several `SWITCHDEV_OBJ_ID_*` and `SWITCHDEV_ATTR_ID_*` types; `br_mrp_switchdev_set_ring_role` and `br_mrp_switchdev_set_in_role` intentionally try a second `sw_backup` path when pure HW is unavailable, but the visible conditionals are asymmetric and worth reviewing carefully.

## `sources/bpf-next/net/bridge/br_mst.c`
Purpose: Multiple Spanning Tree (MST) support for bridge VLAN instances, including enable/disable, per-MSTI state control, VLAN-to-MSTI mapping, switchdev offload hooks, and netlink encoding/parsing.

- Global enable tracking uses `DEFINE_STATIC_KEY_FALSE(br_mst_used)`, `br_mst_enabled`, `br_mst_set_enabled`, and `br_mst_uninit`. Enabling MST is blocked while any bridge port already has VLANs configured.
- Query helpers `br_mst_get_info` and `br_mst_get_state` expose VLAN membership and per-port state for a given MST instance identifier (`msti`).
- State propagation is implemented by `br_mst_set_state`, `br_mst_vlan_set_state`, `br_mst_vlan_sync_state`, `br_mst_vlan_set_msti`, and `br_mst_vlan_init_state`. Bridge-master VLANs own `msti`; per-port VLAN state follows either inherited MSTI state or defaults to disabled for new instances.
- Netlink support consists of `br_mst_info_size`, `br_mst_fill_info`, `br_mst_process_one`, and `br_mst_process`, with strict policy validation for `IFLA_BRIDGE_MST_ENTRY_MSTI` and `..._STATE`.
- Integration role: overlays the normal STP port state model with VLAN-scoped MSTI state and coordinates with switchdev via `SWITCHDEV_ATTR_ID_BRIDGE_MST`, `...PORT_MST_STATE`, and `...VLAN_MSTI`. `br_forward.c` and `br_input.c` consult MST-aware helpers during delivery/filtering.
- Risks/study notes: MST state is spread between bridge master VLAN objects and per-port VLAN objects; MSTI `0` is reserved for CST and intentionally handled outside the dedicated switchdev MST state attribute; the static key means feature activation has system-wide fast-path implications.
