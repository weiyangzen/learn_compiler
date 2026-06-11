## `sources/bpf-next/net/batman-adv/routing.c`
- Purpose: ingress-side packet validation, per-type receive handling, route updates, next-hop selection, and limited packet rewriting for B.A.T.M.A.N. unicast/broadcast/ICMP/multicast/fragment traffic.
- Important symbols: `_batadv_update_route()` swaps `orig_ifinfo->router` under `neigh_list_lock`; `batadv_find_router()` implements router selection plus optional bonding round-robin across `orig_node->ifinfo_list`; `batadv_check_unicast_ttvn()` and `batadv_reroute_unicast_packet()` handle TT-version mismatch and roaming reroute; `batadv_recv_*()` functions are the main per-packet handlers.
- Dependencies/config: tightly coupled to originator tables, translation table, DAT, BLA, fragmentation, TVLV, and `algo_ops->neigh` comparator hooks; multicast receive is compiled only with `CONFIG_BATMAN_ADV_MCAST`.
- Integration role: this is the core receive/routing layer between low-level packet dispatch and higher-level subsystems like TT, DAT, TP meter, and mesh interface delivery.
- Risks/study notes: heavy RCU/refcount/spinlock interplay around routers and bonding candidates; handlers consume `skb` on many branches, so ownership is subtle; TTVN-based rerouting is correctness-critical for roaming; return-code translation between `NET_XMIT_*` and `NET_RX_*` is inconsistent enough to warrant close review, especially in ICMP TTL-exceeded handling.

## `sources/bpf-next/net/batman-adv/routing.h`
- Purpose: public routing/receive API for batman-adv packet classes plus route-update and router-selection helpers.
- Important symbols: exported receive entry points for ICMP, unicast, fragments, broadcast, unicast TVLV, unhandled unicast, multicast; `batadv_update_route()`, `batadv_find_router()`, and `batadv_window_protected()`.
- Dependencies/config: includes `main.h`; `CONFIG_BATMAN_ADV_MCAST` controls whether multicast receive is real or an inline drop stub.
- Integration role: central header consumed by send/originator/packet-dispatch code paths.
- Risks/study notes: the multicast stub frees the skb and returns `NET_RX_DROP`, so callers must treat the API as consuming the buffer in all configurations.

## `sources/bpf-next/net/batman-adv/send.c`
- Purpose: transmit-side encapsulation, next-hop send, fragmentation handoff, and deferred forwarding/rebroadcast queue management.
- Important symbols: `batadv_send_skb_packet()` builds the outer Ethernet header and calls `dev_queue_xmit()`; `batadv_send_skb_to_orig()` resolves router via `batadv_find_router()` and fragments if MTU requires; `batadv_send_skb_{prepare_,}unicast[_4addr]()` build mesh headers; `batadv_forw_packet_*` manages queued broadcast/OGMv1 work items and purge/steal semantics.
- Dependencies/config: depends on routing, fragmentation, TT lookup, gateway client, DAT, hard-interface state, and `batadv_event_workqueue`; `CONFIG_BATMAN_ADV_BATMAN_V` updates per-neighbor last-unicast timestamps.
- Integration role: this is the common egress path used by routing, TP meter, TT TVLV replies, gateway delivery, and rebroadcast logic.
- Risks/study notes: nearly all APIs consume `skb` regardless of success, so callers must not reuse it; queue accounting via `queue_left` and “steal” markers is concurrency-sensitive; broadcast retransmit behavior depends on `if_out->num_bcasts` and wireless assumptions.

## `sources/bpf-next/net/batman-adv/send.h`
- Purpose: send/forwarding API surface and small inline wrappers for TT-based delivery.
- Important symbols: exported forward-packet lifecycle helpers, `batadv_send_skb_to_orig()`, raw broadcast/unicast send functions, broadcast queue/purge functions, and TT/gateway send helpers; inline `batadv_send_skb_via_tt()` and `_4addr()`.
- Dependencies/config: exposes packet subtype constants from `uapi/linux/batadv_packet.h`.
- Integration role: shared contract for routing, TP meter, TT TVLV, and upper mesh egress code.
- Risks/study notes: the API shape assumes ownership transfer of `skb` to send helpers; the header makes that contract important even though C types do not enforce it.

## `sources/bpf-next/net/batman-adv/tp_meter.c`
- Purpose: in-kernel throughput-meter implementation using batman-adv ICMP TP packets, with sender congestion control, ACK processing, receiver reordering, timers, and netlink result reporting.
- Important symbols: `batadv_tp_cwnd()/batadv_tp_update_cwnd()` and `batadv_tp_update_rto()` implement TCP-like RFC5681/RFC6298 behavior; `batadv_tp_send()` is the sender kthread; `batadv_tp_recv_ack()` handles duplicate ACK, fast retransmit, and fast recovery; `batadv_tp_recv_msg()` plus `batadv_tp_handle_out_of_order()` implement receiver-side accumulation and ACK generation.
- Dependencies/config: depends on routing/send for actual delivery, originator lookup, netlink notifications, delayed work, timers, kthreads, and UAPI packet formats `BATADV_TP_MSG` / `BATADV_TP_ACK`.
- Integration role: triggered from ICMP receive path in `routing.c`; reports results outward through netlink and shares the normal batman-adv routing path rather than a special transport.
- Risks/study notes: session lifetime is split across list membership, timer refs, delayed work, and thread refs, so refcount hygiene is critical; receiver startup requires the first packet at `BATADV_TP_FIRST_SEQ`, which the code explicitly notes makes initial loss fatal to session creation; comments acknowledge MSS/MTU assumptions may rely on fragmentation to stay correct.

## `sources/bpf-next/net/batman-adv/tp_meter.h`
- Purpose: exported TP meter lifecycle and receive API.
- Important symbols: `batadv_tp_meter_init()`, `batadv_tp_start()`, `batadv_tp_stop()`, `batadv_tp_meter_recv()`.
- Dependencies/config: minimal public surface over the larger implementation in `tp_meter.c`.
- Integration role: used by ICMP handling and module init/control paths.
- Risks/study notes: API is intentionally narrow; all protocol details stay private to the `.c` file.

## `sources/bpf-next/net/batman-adv/trace.c`
- Purpose: tracepoint instantiation unit.
- Important symbols: `#define CREATE_TRACE_POINTS` before including `trace.h`.
- Dependencies/config: relies on the Linux tracepoint pattern where one C file emits the definitions.
- Integration role: provides the actual tracepoint objects backing `trace_batadv_dbg()`.
- Risks/study notes: no logic here; build correctness depends on exactly one translation unit defining `CREATE_TRACE_POINTS`.

## `sources/bpf-next/net/batman-adv/trace.h`
- Purpose: tracepoint declarations for batman-adv debug logging.
- Important symbols: `TRACE_SYSTEM batadv`; `TRACE_EVENT(batadv_dbg, ...)` records device name, driver name, and formatted message; when `CONFIG_BATMAN_ADV_TRACING` is off, `TRACE_EVENT` is redefined to emit empty inline stubs.
- Dependencies/config: depends on Linux tracepoint macros and `main.h`; `TRACE_INCLUDE_PATH` / `TRACE_INCLUDE_FILE` are set for generated trace code.
- Integration role: bridges batman-adv logging into kernel tracing without forcing tracing support at compile time.
- Risks/study notes: formatting payload is dynamic (`__vstring` from `va_format`), so trace output structure is stable but message contents are free-form.

## `sources/bpf-next/net/batman-adv/translation-table.c`
- Purpose: full translation-table subsystem for client-to-originator mapping, including local/global TT storage, CRC-based consistency, diff/full TVLV sync, roaming, AP isolation, temporary entries, request/response handling, purge, and netlink dump.
- Important symbols: hash helpers `batadv_tt_hash_find()` / `batadv_choose_tt()`; local/global mutators `batadv_tt_local_add()`, `batadv_tt_local_remove()`, `batadv_tt_global_add()`, `batadv_tt_global_del()`; lookup path `batadv_transtable_search()`; sync path `batadv_tt_tvlv_container_update()`, `batadv_send_tt_request()`, `batadv_send_tt_response()`, `batadv_handle_tt_response()`, `batadv_tt_update_orig()`; roaming support `batadv_send_roam_adv()` and roam counters; lifecycle `batadv_tt_init()/free()` and slab-cache init/destroy.
- Dependencies/config: depends on mesh VLAN/originator structures, custom hash tables, TVLV transport, BLA filtering, netlink generic-family dumping, delayed work, and several UAPI TT/ROAM packet structs.
- Integration role: authoritative client-location database feeding unicast encapsulation, reroute-on-roam/TTVN logic, AP isolation checks, and user-visible TT inspection.
- Risks/study notes: state machine is subtle across flags like `NEW`, `PENDING`, `ROAM`, `TEMP`, `WIFI`, `ISOLA`; correctness relies on RCU plus per-bucket/per-entry/per-orig locks and krefs; MTU limits can cause new local entries to be ignored or aggressive purging via `batadv_tt_local_resize_to_mtu()`; diff-vs-full sync depends on TTVN, cached last changeset, and CRC checks, so partial desync handling is a key study area.

## `sources/bpf-next/net/batman-adv/translation-table.h`
- Purpose: public TT API and one inline refcount helper.
- Important symbols: init/free, local/global dump, local add/remove, global-origin purge, client lookup (`batadv_transtable_search()`), client ownership/roaming/isolation queries, commit/resize helpers, temporary-entry add, cache init/destroy, and inline `batadv_tt_global_entry_put()`.
- Dependencies/config: exposes TT types through `main.h` and kernel netlink/skbuff types.
- Integration role: shared header for routing, sending, netlink, and mesh-interface code that needs TT services.
- Risks/study notes: exported API spans data-plane, control-plane, and memory-cache lifecycle concerns, so call ordering during init/teardown matters.
