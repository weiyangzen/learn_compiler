## `sources/bpf-next/net/batman-adv/mesh-interface.c`
- Purpose: implements the batman-adv mesh netdevice lifecycle and datapath edges: netdev ops, TX/RX entrypoints, VLAN object management, ethtool stats, and rtnl link registration.
- Important symbols: `batadv_interface_tx()` is the main egress classifier; it rejects nested `ETH_P_BATMAN`, runs BLA/DAT/TT hooks, decides broadcast vs unicast vs multicast-optimized forwarding, and updates per-CPU counters. `batadv_interface_rx()` decapsulates already-parsed batman-adv payload back into the local Ethernet receive path and applies AP isolation/BLA checks.
- VLAN handling centers on `batadv_meshif_vlan_get/create/destroy_vlan()`, plus netdev VLAN callbacks `batadv_interface_add_vid()` and `batadv_interface_kill_vid()`. VLAN objects are RCU-visible, `kref`-managed, and tied to TT local entries for the mesh interface MAC.
- Initialization/config: `batadv_meshif_init_early()` sets Ethernet defaults, random MAC, VLAN filter capability, noqueue/lltx flags, and ethtool ops. `batadv_meshif_init_late()` allocates per-CPU counters and initializes many atomics, with several defaults gated by `CONFIG_BATMAN_ADV_BLA`, `DAT`, `MCAST`, and `DEBUG`.
- Dependencies/integration: heavily coupled to TT (`batadv_tt_local_add/remove`, `batadv_send_skb_via_tt`), multicast (`batadv_mcast_forw_mode/send/mcsend`), DAT, gateway handling, BLA, hard-interface selection, and routing algorithm selection. `batadv_link_ops` exposes the device to rtnetlink.
- Risks: TX path mutates and may reallocate `skb` in several helpers, so header pointers are repeatedly reacquired; missing that pattern elsewhere would be dangerous. VLAN create path takes `meshif_vlan_list_lock` and then calls `batadv_meshif_vlan_get()` which itself walks under RCU; worth studying for lock/lookup conventions. Broadcast/unicast decision logic has many feature-specific drops, so regressions here can silently blackhole traffic.
- Study notes: follow the packet path from `ndo_start_xmit` into TT/DAT/gateway/multicast helpers, then compare with `batadv_interface_rx()` to understand encapsulation boundaries and where local bridge isolation is enforced.

## `sources/bpf-next/net/batman-adv/mesh-interface.h`
- Purpose: public interface for mesh-interface support.
- Important symbols: declares `batadv_skb_head_push()`, `batadv_interface_rx()`, `batadv_meshif_is_valid()`, `batadv_meshif_create_vlan()`, `batadv_meshif_vlan_get()`, and exported `batadv_link_ops`.
- Lifetime API: `batadv_meshif_vlan_put()` is the inline refcount drop helper paired with `batadv_meshif_vlan_release()`.
- Dependencies: depends on `main.h` types like `batadv_priv`, `batadv_meshif_vlan`, and `batadv_orig_node`; also kernel `kref`, `netdevice`, and `skbuff`.
- Integration role: this header is the contract consumed by netlink, RX handling, and mesh/VLAN management elsewhere.
- Risks/study notes: only the `put()` helper is inline here; all concurrency and object semantics live in the `.c`, so read both together when tracing VLAN lifetime.

## `sources/bpf-next/net/batman-adv/multicast.c`
- Purpose: owns multicast optimization state: local multicast listener announcements (MLAs), multicast capability/interest flags learned from TVLVs, periodic recomputation, forwarding-mode selection, and netlink dump support for per-originator multicast flags.
- Important symbols: `batadv_mcast_mla_flags_get()` derives local advertised state from bridge presence, querier/router visibility, and MTU capability; `__batadv_mcast_mla_update()` rebuilds local multicast listener TT state; `batadv_mcast_forw_mode()` chooses `BCAST`, `UCASTS`, `MCAST`, or `NONE` for outgoing multicast frames.
- Forwarding decision logic: checks protocol-specific snoopability and routability (`*_check_ipv4/ipv6()`), counts interested receivers via TT and multiple “want all” counters/lists, and falls back to flooding for unsnoopables or when optimized packet format/fanout is unsuitable.
- State propagation: `batadv_mcast_tvlv_ogm_handler()` decodes multicast TVLV flags from originators and updates counters plus RCU lists like `want_all_ipv4_list`, `want_all_rtr4_list`, etc. `batadv_mcast_tvlv_flags_get()` normalizes disabled/legacy cases into conservative want-all behavior.
- Dependencies/integration: bridges (`br_multicast_*` APIs), IPv4/IPv6 IGMP/MLD parsing, TT local/global storage, TVLV registration, workqueue scheduling, originator capability bits, and mesh netlink reporting via `batadv_mcast_mesh_info_put()` / `batadv_mcast_flags_dump()`.
- Configuration: much of the file is behind `CONFIG_BATMAN_ADV_MCAST`; IPv6-specific pieces also gate on `CONFIG_IPV6` or `CONFIG_IPV6_MROUTE`, and bridge querier warnings depend on `CONFIG_BRIDGE_IGMP_SNOOPING`.
- Risks: many list/counter transitions rely on holding `orig->mcast_handler_lock` plus `want_lists_lock`; this is subtle stateful code. Local MLA updates mutate TT state under `mla_lock`, but collection happens before the lock, so stale topology snapshots are possible by design. Error paths often convert parse/allocation failures into drops or flooding decisions, which matters for debugging behavior under memory pressure.
- Study notes: read this together with `multicast_forw.c`; this file decides who should receive multicast and tracks distributed capability, while `multicast_forw.c` implements the packet format and forwarding mechanics.

## `sources/bpf-next/net/batman-adv/multicast.h`
- Purpose: exported multicast optimization interface plus compile-time stubs.
- Important symbols: `enum batadv_forw_mode` defines the policy boundary consumed by mesh TX: `BATADV_FORW_BCAST`, `BATADV_FORW_UCASTS`, `BATADV_FORW_MCAST`, `BATADV_FORW_NONE`.
- Public API under `CONFIG_BATMAN_ADV_MCAST`: mode selection, multicast fanout send path, init/free hooks, netlink info dump, originator purge cleanup, and helpers implemented in `multicast_forw.c` for tracker TVLV handling and multicast packet construction.
- Stub behavior when multicast is disabled: mode always degrades to broadcast, send helpers free/drop the skb, info dump becomes no-op or `-EOPNOTSUPP`.
- Integration role: central abstraction layer letting callers compile without `#ifdef` noise while preserving conservative fallback semantics.
- Risks/study notes: the disabled-mode stubs are behaviorally significant, especially `batadv_mcast_forw_send()` and `batadv_mcast_forw_mcsend()` consuming the skb.

## `sources/bpf-next/net/batman-adv/multicast_forw.c`
- Purpose: implements the batman-adv multicast packet format with tracker TVLVs, including local encapsulation, destination list packing, next-hop partitioning, and forwarding/decapsulation behavior.
- Important symbols: `batadv_mcast_forw_push()` builds a multicast header plus tracker TVLV onto an outgoing skb; `batadv_mcast_forw_packet()` parses a received or locally built multicast packet, splits destinations by next hop, unicasts per next hop, and decides whether the local node should decapsulate the payload.
- Data format mechanics: header sizing is computed by `batadv_mcast_forw_packet_hdrlen()`. Destination MACs are pushed from TT/want-all lists, with 2-byte padding required for even destination counts. `batadv_mcast_forw_push_adjust_padding()` fixes estimate-vs-actual parity mismatches after BLA filtering and dedup side effects.
- Routing integration: per-destination next hops come from `batadv_orig_to_router()`. `batadv_mcast_forw_scrub_dests()` zeroes destinations not belonging to the current next hop in a copy, while removing current-hop destinations from the original skb to avoid duplicate sends.
- Packet shrinking: `batadv_mcast_forw_shrink_tracker()` compacts zeroed destination slots and rewrites tracker length, TVLV length, and multicast header `tvlv_len`; this keeps forwarded copies structurally valid after destination partitioning.
- Dependencies/integration: used by `multicast.c` for optimized mode selection and by mesh TX when `BATADV_FORW_MCAST` is chosen. Depends on TT lookups, BLA gateway suppression, originator routing, and unicast send primitives.
- Risks: this file does low-level skb head manipulation and in-place memmoves; correctness depends on linearized TVLV regions and accurate header offsets. Duplicate destinations are not obviously deduplicated here, so correctness depends on upstream list/counter semantics. Failure to keep padding/header math consistent would corrupt packet parsing on receivers.
- Study notes: trace `batadv_mcast_forw_push_tvlvs()` and `batadv_mcast_forw_packet()` together; they are the encode/decode halves of the same on-wire tracker representation.

## `sources/bpf-next/net/batman-adv/netlink.c`
- Purpose: generic-netlink control plane for batman-adv: mesh settings, hard-interface settings, VLAN settings, throughput meter control, data dumps, and multicast notifications.
- Important symbols: `batadv_netlink_family` registers the family, policy, operation table, multicast groups, and `pre_doit/post_doit` hooks. `batadv_pre_doit()` resolves and stores mesh/hardif/VLAN objects in `info->user_ptr[]` based on internal op flags; `batadv_post_doit()` releases them.
- Configuration surface: `batadv_netlink_mesh_fill()` and `batadv_netlink_set_mesh()` expose and mutate mesh-wide state such as OGM aggregation, AP isolation, isolation marks, bonding, BLA/DAT enablement, fragmentation, gateway parameters, hop penalty, debug log level, multicast force-flood/fanout, and `orig_interval`. Several attributes are `#ifdef`-guarded by optional features.
- Object-specific handlers: hard-interface get/set/dump use `batadv_netlink_hardif_fill()` and support per-hardif hop penalty plus BATMAN_V ELP/throughput override. VLAN get/set/notify expose `BATADV_ATTR_VLANID` and AP isolation.
- Dependencies/integration: validates mesh devices via `batadv_meshif_is_valid()`, resolves hard interfaces through hardif helpers, resolves VLANs through mesh VLAN helpers, and delegates many dump paths to other subsystems (`algo`, `tt`, `orig`, `gw`, `bla`, `dat`, `mcast`).
- Netlink ABI details: `batadv_netlink_policy` is the attribute schema visible to userspace; multicast groups `CONFIG` and `TPMETER` drive async notifications. `resv_start_op = BATADV_CMD_SET_VLAN + 1` marks commands after setters as reserved for stricter validation policy.
- Risks: setters mostly perform minimal semantic validation beyond type/range clamps; behavior often relies on downstream helpers. `batadv_pre_doit()` multiplexes `info->user_ptr[1]` between hardif and VLAN, enforced by internal flag checks; extending ops incorrectly could break lifetime handling.
- Study notes: this file is the best entrypoint for discovering externally configurable state and the netlink ABI names corresponding to internal atomics/flags.

## `sources/bpf-next/net/batman-adv/netlink.h`
- Purpose: public declarations for the batman-adv generic-netlink subsystem.
- Important symbols: register/unregister hooks, lookup helpers `batadv_netlink_get_meshif()` and `batadv_netlink_get_hardif()`, TP meter notification API, and exported `batadv_netlink_family`.
- Dependencies: uses `main.h` types, `netlink_callback`, and fixed-width integer types.
- Integration role: thin header consumed by dump/notify code in other subsystems such as multicast and originator handling.
- Risks/study notes: semantics of returned references are not documented here; callers must follow the `.c` implementation for refcount ownership.

## `sources/bpf-next/net/batman-adv/originator.c`
- Purpose: manages originator nodes, per-originator/per-neighbor/per-interface/VLAN subobjects, hash storage, route-neighbor selection helpers, purge workers, and netlink dump integration for originator and neighbor views.
- Important symbols: `batadv_orig_hash_find()` is the core lookup; `batadv_orig_node_new()` initializes a new originator with multicast defaults, fragment buffers, TT/DAT state, and an untagged VLAN object; `batadv_orig_to_router()` resolves the current next-hop neighbor for an originator address.
- Lifetime/concurrency: nearly every object is RCU-visible and `kref`-managed (`orig_node`, `neigh_node`, `hardif_neigh`, `orig_ifinfo`, `neigh_ifinfo`, `orig_node_vlan`). Release paths often unlink from hlist under spinlock and defer free with `kfree_rcu()` or `call_rcu()`.
- Purge logic: `batadv_purge_orig_ref()` iterates the hash, purges stale originators and subordinate structures, removes timed-out originators from gateway and TT state, and triggers gateway election. `batadv_purge_orig_node()` recomputes best routes after neighbor/ifinfo changes using algorithm callbacks.
- Routing integration: best-neighbor selection delegates to algorithm ops (`bao->neigh.cmp`), while per-interface route updates call `batadv_update_route()`. Hard-interface neighbor creation optionally invokes algorithm-specific `hardif_init`.
- Dependencies/integration: tied to hard-interface state, TT global deletion, fragmentation cleanup, DAT initialization, gateway tracking/election, multicast purge callbacks, routing algorithm hooks, and netlink dump functions. `batadv_hardif_neigh_dump()` and `batadv_orig_dump()` use `netlink.c` helpers to resolve mesh/hardif context.
- Risks: locking is distributed across several per-object locks, with list traversal under RCU and mutation under BH-disabled spinlocks. Purge paths can cascade into routing, TT, fragment, gateway, and multicast cleanup, making ordering important. `batadv_compare_eth(orig_node, data)` in `batadv_orig_hash_find()` relies on MAC-at-struct-start layout knowledge.
- Study notes: understand the object graph first: `orig_node` owns neighbor list, per-VLAN list, and per-outgoing-interface info; neighbors additionally point to shared `hardif_neigh` objects. Then follow purge and route recomputation to see how stale topology is cleaned up.

## `sources/bpf-next/net/batman-adv/originator.h`
- Purpose: declarations and inline refcount helpers for originator, neighbor, and related subobjects.
- Important symbols: creation/lookup APIs for originators, neighbor nodes, hardif neighbors, orig/neigh ifinfo, and originator VLAN objects; dump functions; purge hooks; hash lookup; and `batadv_choose_orig()` for MAC-to-bucket hashing via `jhash`.
- Lifetime helpers: inline `*_put()` wrappers centralize `kref_put()` for every major originator-related object type.
- Dependencies: relies on `main.h` structure declarations plus kernel `jhash`, `kref`, netlink, and skb types.
- Integration role: shared contract for routing, multicast forwarding, netlink dumps, and other subsystems that need originator/neighbor resolution.
- Risks/study notes: many ownership rules are implicit in names rather than comments; pair this header with the `.c` implementations when tracing refcount flow.
