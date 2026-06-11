## `sources/bpf-next/net/batman-adv/bat_v_ogm.h`
- Purpose: public interface for BATMAN_V OGM lifecycle, interface hooks, originator lookup, primary-interface updates, and packet receive entrypoints.
- Important symbols: `batadv_v_ogm_init/free`, `batadv_v_ogm_aggr_work`, `batadv_v_ogm_iface_enable/disable`, `batadv_v_ogm_orig_get`, `batadv_v_ogm_primary_iface_set`, `batadv_v_ogm_packet_recv`.
- Dependencies/integration: depends on `struct batadv_priv`, `batadv_hard_iface`, `sk_buff`, and workqueue types; this header is the contract other subsystems use to drive BATMAN_V OGM behavior.
- Risks/study notes: implementation is not visible here, so only API shape is knowable; study this alongside BATMAN_V mesh/interface init and receive-path registration to see when these hooks fire.

## `sources/bpf-next/net/batman-adv/bitarray.c`
- Purpose: maintains the sliding receive window for sequence numbers used by batman-adv packet tracking.
- Important symbols: `batadv_bitmap_shift_left()` wraps `bitmap_shift_left`; `batadv_bit_get_packet()` classifies sequence deltas into slightly old, slightly new, much newer, and restart/delayed cases.
- Dependencies/integration: uses `BATADV_TQ_LOCAL_WINDOW_SIZE`, `BATADV_EXPECTED_SEQNO_RANGE`, bitmap helpers, and `batadv_dbg()` for anomaly reporting; callers provide `seq_num_diff` and decide whether to `set_mark`.
- Risks/study notes: correctness depends on callers computing `seq_num_diff` consistently and on window-size constants matching protocol expectations; the `void *priv` cast to `batadv_priv` is loose typing used only for debug logging.

## `sources/bpf-next/net/batman-adv/bitarray.h`
- Purpose: inline helpers for querying and marking the sequence-number bitmap, plus the exported window-update routine.
- Important symbols: `batadv_test_bit()` checks whether `curr_seqno` is inside the tracked window of `last_seqno`; `batadv_set_bit()` marks a relative offset if within bounds.
- Dependencies/integration: relies on `test_bit`, `set_bit`, and `BATADV_TQ_LOCAL_WINDOW_SIZE`; these helpers are the low-level primitives used by OGM/broadcast duplicate tracking code.
- Risks/study notes: window math is intentionally relative to the newest sequence number; negative or too-large offsets silently no-op, so callers must treat failed marks as drops rather than errors.

## `sources/bpf-next/net/batman-adv/bridge_loop_avoidance.c`
- Purpose: implements BLA by tracking backbone gateways and per-client claims, exchanging control information via ARP-encoded claim frames, suppressing duplicate LAN traffic, and reporting loops.
- Important symbols/config: claim/backbone hash helpers (`batadv_claim_hash_find`, `batadv_backbone_hash_find`), claim mutation (`batadv_bla_add_claim`, `batadv_bla_del_claim`), frame parser/handlers (`batadv_bla_process_claim`, `batadv_handle_claim/unclaim/announce/request`), periodic maintenance (`batadv_bla_periodic_work`), data-path gates (`batadv_bla_rx`, `batadv_bla_tx`), netlink dumps, and timers/constants such as `BATADV_BLA_*`.
- Dependencies/integration: tightly coupled to `hash.*`, `hard-interface`, `originator`, translation table deletion, VLAN parsing, workqueues, uevents, and DAT via `batadv_bla_check_claim`; it sits on both ingress and egress hot paths and also exposes state over generic netlink.
- Risks: concurrency is intricate: RCU list walks, per-bucket locks, per-claim/backbone locks, and `kref` lifetimes all interact; request synchronization temporarily blocks multicast/broadcast forwarding; VLAN/QinQ parsing intentionally drops deeper encapsulated claim traffic; some fields are updated while iterating RCU-protected structures and require careful lock expectations.
- Study notes: follow the lifecycle `batadv_bla_init -> tx/rx claim processing -> periodic announce/purge -> netlink dump`; the CRC model is simple XOR of per-claim `crc16()` values, so ownership changes directly alter synchronization behavior.

## `sources/bpf-next/net/batman-adv/bridge_loop_avoidance.h`
- Purpose: public BLA API with feature-gated stubs when `CONFIG_BATMAN_ADV_BLA` is disabled.
- Important symbols: `batadv_bla_rx/tx`, backbone-query helpers, claim/netlink dump functions, status/origin updates, init/free, and `batadv_bla_is_loopdetect_mac()` for the `BA:BE` loopdetect prefix.
- Dependencies/integration: included by DAT, hard-interface, and receive/transmit paths to make BLA optional at build time without `#ifdef` spread elsewhere.
- Risks/study notes: disabled-mode stubs are not uniform semantically (`batadv_bla_init()` returns `1`, claim checks return `true`, dump calls return `-EOPNOTSUPP`); callers must already encode those expectations.

## `sources/bpf-next/net/batman-adv/distributed-arp-table.c`
- Purpose: implements DAT as a local ARP/DHCP cache plus a DHT-style replication/lookup mechanism across candidate originators.
- Important symbols/config: local cache management (`batadv_dat_entry_hash_find/add`, purge worker), DHT routing (`batadv_dat_select_candidates`, `batadv_dat_forward_data`), ARP snooping helpers, DHCPACK parsers/snoopers, TVLV capability advertisement, and netlink dumping via `batadv_dat_cache_dump`.
- Dependencies/integration: depends on BLA claim ownership checks, TVLV registration, originator table traversal, send path helpers for `BATADV_P_DAT_DHT_GET/PUT/CACHE_REPLY`, and translation-table send functions; it is invoked from both local bridge-facing traffic and mesh-facing encapsulated traffic.
- Risks: VLAN awareness is hashed into DAT keys, but `batadv_compare_dat()` and `batadv_dat_entry_hash_find()` compare only IPv4 address, so hash-bucket collisions across VIDs would alias entries; candidate selection is an O(n) scan over originators per selection round; packet parsing assumes callers have set MAC/network headers correctly; DHCP option overload is explicitly unsupported.
- Study notes: the core fast paths are “snoop ARP request, answer locally if cached, else DHT_GET” and “snoop ARP/DHCP reply, populate cache, DHT_PUT”; the DHT is selection-based rather than a standalone storage protocol.

## `sources/bpf-next/net/batman-adv/distributed-arp-table.h`
- Purpose: DAT public API and inline helpers for assigning DHT addresses and accounting DAT packet subtypes.
- Important symbols: snoop hooks for outgoing/incoming ARP and DHCPACK traffic, `batadv_dat_drop_broadcast_packet`, `batadv_dat_init/free`, `batadv_dat_cache_dump`, `BATADV_DAT_ADDR_MAX`, `batadv_dat_init_orig_node_addr`, `batadv_dat_init_own_addr`, and `batadv_dat_inc_counter`.
- Dependencies/integration: feature-gated on `CONFIG_BATMAN_ADV_DAT`; consumers can call these hooks unconditionally and get inert stubs when DAT is disabled.
- Risks/study notes: disabled-mode stubs intentionally vary between `false`, `0`, and `-EOPNOTSUPP`; address assignment depends on `batadv_choose_orig()` from outside this subset.

## `sources/bpf-next/net/batman-adv/fragmentation.c`
- Purpose: receives, buffers, merges, forwards, and transmits batman-adv L2 fragments for oversized payloads.
- Important symbols/config: fragment-chain cleanup (`batadv_frag_clear_chain`, `batadv_frag_purge_orig`), receive buffering/merge (`batadv_frag_insert_packet`, `batadv_frag_merge_packets`, `batadv_frag_skb_buffer`), forward-without-merge (`batadv_frag_skb_fwd`), and transmit fragmentation (`batadv_frag_create`, `batadv_frag_send_packet`); bounded by `BATADV_FRAG_*`.
- Dependencies/integration: uses per-originator fragment tables, next-hop resolution from originator/routing state, and send helpers; mesh MTU logic in hard-interface code relies on the same fragmentation constants.
- Risks: incoming fragments are forcibly linearized; chains are bucketed by `seqno % BATADV_FRAG_BUFFER_COUNT`, so a reused bucket with a different sequence number clears prior state; mismatched `total_size`, duplicates, or oversized chains drop the whole chain; transmit path refuses more than 16 fragments.
- Study notes: receive path has three outcomes by design: merged skb, buffered fragment, or drop; transmit path fragments from the tail so the last fragment reuses the original skb.

## `sources/bpf-next/net/batman-adv/fragmentation.h`
- Purpose: public fragmentation API and timeout predicate for per-originator fragment chains.
- Important symbols: `batadv_frag_purge_orig`, `batadv_frag_skb_fwd`, `batadv_frag_skb_buffer`, `batadv_frag_send_packet`, and inline `batadv_frag_check_entry()`.
- Dependencies/integration: used by receive/forward logic and originator cleanup code.
- Risks/study notes: timeout only checks non-empty chains; callers still own locking and purge policy selection.

## `sources/bpf-next/net/batman-adv/gateway_client.c`
- Purpose: manages gateway-client state: selected gateway tracking, gateway list mutation, reselection/election, DHCP recipient parsing, and “current best gateway” checks.
- Important symbols/config: refcounted gateway objects (`batadv_gw_node_release`, `batadv_gw_node_get`, `batadv_gw_node_put` in header), selection helpers (`batadv_gw_get_selected_gw_node/orig`, `batadv_gw_select`, `batadv_gw_reselect`, `batadv_gw_election`, `batadv_gw_check_election`), list maintenance (`batadv_gw_node_add/update/delete/free`), `batadv_gw_dhcp_recipient_get`, and `batadv_gw_out_of_range`.
- Dependencies/integration: depends on `algo_ops->gw` callbacks, originator/router/neigh state, translation table lookup, uevent emission, and gateway TVLV data from `gateway_common.c`.
- Risks: selection is distributed across algorithm callbacks and mutable RCU state; `batadv_gw_out_of_range()` is heuristic and only meaningful for DHCP-to-server unicast traffic; incorrect DHCP header parsing would misclassify packets, though the checks are conservative.
- Study notes: the observable state machine is “gateway announced via TVLV -> list updated -> client reselection flag set -> election chooses/changes current gateway -> uevent emitted”.

## `sources/bpf-next/net/batman-adv/gateway_client.h`
- Purpose: gateway-client public API and inline refcount release helper.
- Important symbols: election/status APIs, gateway list mutation APIs, `batadv_gw_dump`, DHCP helpers, selected-gateway getters, and inline `batadv_gw_node_put()`.
- Dependencies/integration: consumers include this to interact with GW client/server state without knowing list internals.
- Risks/study notes: ownership is explicit; any getter returning a `gw_node` or `orig_node` reference must be paired with the corresponding `put`.

## `sources/bpf-next/net/batman-adv/gateway_common.c`
- Purpose: shared gateway capability advertisement/consumption layer via TVLV, independent of the selection algorithm.
- Important symbols: `batadv_gw_tvlv_container_update()` publishes local gateway bandwidth when in server mode; `batadv_gw_tvlv_ogm_handler_v1()` parses remote GW capability and updates gateway nodes; `batadv_gw_init/free()` register/unregister the TVLV handler.
- Dependencies/integration: bridges `bat_priv->gw.mode` and bandwidth atomics to TVLV containers, and feeds parsed TVLV data into `batadv_gw_node_update()` and gateway reselection.
- Risks/study notes: zero bandwidth is treated as “not a gateway”; malformed or undersized TVLV data collapses to removal semantics rather than partial update.

## `sources/bpf-next/net/batman-adv/gateway_common.h`
- Purpose: shared gateway declarations and simple enums/constants.
- Important symbols: `enum batadv_bandwidth_units`, string constants for gateway modes, and init/container-update/free prototypes.
- Dependencies/integration: small coordination header used by gateway core and configuration/reporting code.
- Risks/study notes: mostly declarative; mode names are ABI-adjacent user-facing strings.

## `sources/bpf-next/net/batman-adv/hard-interface.c`
- Purpose: owns hard-interface discovery, validation, activation/deactivation, primary-interface selection, notifier handling, MTU/headroom recalculation, wifi capability detection, and mesh enslaving/unenslaving.
- Important symbols/config: lifecycle/refcount (`batadv_hardif_release`, `batadv_hardif_get_by_netdev`, add/remove helpers), validation (`batadv_is_on_batman_iface`, `batadv_is_valid_iface`), wifi detection, broadcast optimization (`batadv_hardif_no_broadcast`), primary selection/update, MTU logic (`batadv_hardif_min_mtu`, `batadv_update_min_mtu`), enable/disable paths, and `batadv_hard_if_notifier`.
- Dependencies/integration: central integration point for BLA (`batadv_bla_update_orig_address`), DAT own-address initialization, gateway client stop checks, originator/send cleanup, mesh-interface linkage, algorithm-specific iface hooks, and the global packet handler registration.
- Risks: locking is split across RTNL, RCU, spinlocks, and `kref`; recursive parent lookup across namespaces avoids batman-over-batman but depends on `iflink` correctness; state transitions (`NOT_IN_USE`, `INACTIVE`, `TO_BE_ACTIVATED`, `ACTIVE`, `TO_BE_REMOVED`) are subtle; MTU warnings and fragmentation behavior are policy-heavy and can affect interoperability.
- Study notes: the key operational path is `NETDEV_REGISTER -> add hardif -> enable_interface -> notifier UP activates -> primary_if_select/update_addr`; the disable path also purges routing/originator references and outstanding packets.

## `sources/bpf-next/net/batman-adv/hard-interface.h`
- Purpose: hard-interface public API plus interface/broadcast state enums and primary-interface getter.
- Important symbols: `enum batadv_hard_if_state`, `enum batadv_hard_if_bcast`, enable/disable/MTU helpers, `batadv_hardif_put()`, and inline `batadv_primary_if_get_selected()`.
- Dependencies/integration: widely included by subsystems that need the current primary hard interface or need to manage hard-interface lifetime.
- Risks/study notes: `batadv_primary_if_get_selected()` returns a refcounted pointer from an RCU-protected field; misuse is an easy lifetime bug.

## `sources/bpf-next/net/batman-adv/hash.c`
- Purpose: allocates, initializes, destroys, and lock-class-tags the generic per-bucket hlist hashtable used throughout batman-adv.
- Important symbols: `batadv_hash_new`, `batadv_hash_destroy`, `batadv_hash_set_lock_class`, and private `batadv_hash_init`.
- Dependencies/integration: paired with the inline add/remove operations in `hash.h`; BLA and DAT use separate hash instances with custom compare/hash callbacks.
- Risks/study notes: this file manages only container memory, not element reclamation; callers must purge entries first.

## `sources/bpf-next/net/batman-adv/hash.h`
- Purpose: generic inline hashtable operations and callback typedefs.
- Important symbols: callback types `batadv_hashdata_compare_cb` / `batadv_hashdata_choose_cb`, `struct batadv_hashtable`, inline `batadv_hash_add()`, and inline `batadv_hash_remove()`.
- Dependencies/integration: the design is RCU-friendly but caller-managed; compare and choose callbacks define the table’s logical key and must remain consistent.
- Risks/study notes: per-bucket spinlocks serialize mutation, but readers are external; `batadv_hash_remove()` returns the removed `hlist_node *` as `void *`, so callers must cast correctly and handle the dropped hash reference themselves.

## `sources/bpf-next/net/batman-adv/log.c`
- Purpose: minimal debug logging backend that funnels formatted messages into the `trace_batadv_dbg` tracepoint.
- Important symbols: `batadv_debug_log()`.
- Dependencies/integration: used behind macros in `log.h`; runtime debug filtering happens before this function is called.
- Risks/study notes: almost no logic here; behavior is mainly determined by tracepoint consumers and compile-time debug config.

## `sources/bpf-next/net/batman-adv/log.h`
- Purpose: debug-level definitions and logging macros for debug trace, info, and error output.
- Important symbols/config: `enum batadv_dbg_level`, `batadv_dbg`, `batadv_dbg_ratelimited`, `batadv_info`, `batadv_err`, and feature-gated `batadv_debug_log_setup/cleanup`.
- Dependencies/integration: ties `bat_priv->log_level` to trace output and also mirrors important messages to kernel log via `pr_info/pr_err`.
- Risks/study notes: when `CONFIG_BATMAN_ADV_DEBUG` is off, debug macros compile away; `batadv_info/err` still evaluate `netdev_priv()` and emit kernel log entries.

## `sources/bpf-next/net/batman-adv/main.c`
- Purpose: module entry/exit, mesh-interface init/free orchestration, packet receive dispatch registration, common helpers, and user-event emission.
- Important symbols/config: globals `batadv_hardif_list`, `batadv_hardif_generation`, `batadv_event_workqueue`, dispatch table `batadv_rx_handler[]`, `batadv_init/exit`, `batadv_mesh_init/free`, `batadv_batman_skb_recv`, `batadv_recv_handler_register/unregister`, `batadv_get_vid`, `batadv_skb_set_priority`, and `batadv_throw_uevent`.
- Dependencies/integration: wires together TT, originator, BATMAN_V, BLA, DAT, multicast, GW, hard-interface notifier, rtnl link ops, and generic netlink; `batadv_recv_handler_init()` also contains `BUILD_BUG_ON()` protocol-size checks that act as ABI guards against packet-struct drift.
- Risks: init/unwind order matters because many subsystems depend on TT/originator state; receive dispatch trusts `packet_type` indexing after only a short header/version check; mesh-free ordering intentionally avoids late RCU callbacks touching freed TT data.
- Study notes: this is the best entrypoint for the subset: follow module init, then mesh init order, then receive handler installation to understand how the rest of the files plug together.

## `sources/bpf-next/net/batman-adv/main.h`
- Purpose: central constants, mesh/global enums, protocol timing/size tunables, and common inline utilities shared across batman-adv.
- Important symbols/config: version strings, protocol constants like `BATADV_TTL`, `BATADV_TQ_LOCAL_WINDOW_SIZE`, BLA/DAT/fragmentation timeouts and limits, mesh/gateway uevent enums, helper macros `batadv_seq_before/after`, `batadv_atomic_dec_not_zero`, per-cpu counter helpers, `BATADV_SKB_CB`, and inline helpers `batadv_print_vid`, `batadv_compare_eth`, `batadv_has_timed_out`.
- Dependencies/integration: nearly every file in the subset includes this; it is the configuration hub controlling behavior across OGM windows, MTU/fragmentation limits, BLA timing, DAT timeouts, and receive-path conventions.
- Risks/study notes: changing these constants has wide cross-subsystem impact; `BATADV_EXPECTED_SEQNO_RANGE` and sequence helpers encode wraparound assumptions; the self-include `#include "main.h"` near the bottom is harmless because of include guards but is unusual and worth noting during cleanup reviews.
