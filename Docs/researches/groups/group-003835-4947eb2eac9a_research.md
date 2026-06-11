## `sources/bpf-next/include/net/libeth/xdp.h`
- Purpose: central libeth XDP/XSK helper header for generic Rx, `XDP_TX`, `.ndo_xdp_xmit()`, queue sharing/locking, timer-driven cleanup, buffer lifecycle, and driver boilerplate generation.
- Important symbols: `LIBETH_XDP_{PASS,DROP,ABORTED,TX,REDIRECT}` verdict bits; `struct libeth_xdp_buff` extends `xdp_buff` with `desc` and flexible `priv[]` while preserving layout compatibility with `xdp_buff_xsk`; `struct libeth_xdp_tx_frame`, `struct libeth_xdp_tx_bulk`, `struct libeth_xdpsq`, and `struct libeth_xdp_tx_desc` form the generic Tx abstraction.
- Configuration/layout constraints: heavy use of `static_assert`, alignment macros, and little-endian optimization via `__LIBETH_WORD_ACCESS`; stack-allocation helpers intentionally use `__uninitialized` for hot paths.
- Dependencies: Linux XDP core, BPF tracing, page pool/netmem DMA helpers, `net/libeth/rx.h`, `net/libeth/tx.h`, and AF_XDP pool types.
- Integration role: drivers provide queue prep / descriptor fill / finalize callbacks, then compose standardized Rx and Tx flows through macros like `LIBETH_XDP_DEFINE_FLUSH_TX`, `LIBETH_XDP_DEFINE_RUN`, and `LIBETH_XDP_DEFINE_FINALIZE`.
- Risks: correctness depends on ABI-like struct compatibility with `xdp_buff_xsk`; queue locking is conditional on a static key and per-queue `share` bit, so prep/finalize logic must match; bulk flush failures partially send and trigger exception cleanup; DMA sync/unmap paths differ by frame type and are easy to misuse in driver callbacks.
- Study notes: follow the major execution paths separately: Rx buffer assembly (`libeth_xdp_process_buff`), program execution (`__libeth_xdp_run_prog` / `__libeth_xdp_run_pass`), bulk Tx enqueue/flush (`libeth_xdp_tx_xmit_bulk`), and Tx completion (`__libeth_xdp_complete_tx`). The macro layer is large but mostly wraps these core primitives.

## `sources/bpf-next/include/net/libeth/xsk.h`
- Purpose: AF_XDP-specific layer built on top of `libeth/xdp.h`, covering XSK-backed `XDP_TX`, XSK Tx metadata offload, zero-copy Rx processing, fill-queue refilling, and wakeup handling.
- Important symbols: `libeth_xsk_tx_queue_bulk`, `libeth_xsk_tx_fill_buf`, `libeth_xsk_xmit_do_bulk`, `libeth_xsk_process_buff`, and `struct libeth_xskfq`; `libeth_xsktmo` is a sentinel used to select the minimal checksum-offload metadata ops path.
- Configuration: guarded `static_assert` ties `XDP_TXMD_FLAGS_VALID` to `LIBETH_XDP_TX_XSKMD`; metadata support is compile-time and runtime mixed, with a fast path when no metadata ops are present.
- Dependencies: `net/xdp_sock_drv.h`, AF_XDP DMA helpers, XSK pool descriptor APIs, and all generic libeth XDP abstractions from `xdp.h`.
- Integration role: lets NIC drivers share the generic descriptor submission path while swapping in XSK-specific queueing, DMA syncing, metadata, and zero-copy skb construction through `LIBETH_XSK_DEFINE_*` macros.
- Risks: frag chaining relies on `xsk_buff_get_frag()` and container casts; bulk flush failure paths must free XSK buffers correctly; `libeth_xsk_xmit_do_bulk` assumes queue lock/cleanup already happened and that `prep` returns `U32_MAX`, so driver contract violations will silently corrupt behavior.
- Study notes: compare the XSK helpers directly against the non-XSK equivalents in `xdp.h`; most differences are buffer ownership, zero-copy skb creation, and metadata/DMA handling rather than overall control flow.

## `sources/bpf-next/include/net/llc.h`
- Purpose: top-level public LLC SAP header defining addressing, SAP object layout, socket hash structures, lifecycle APIs, and optional proc/sysctl hooks.
- Important symbols: `struct llc_addr`, `struct llc_sap`, `llc_sk_dev_hash()`, `llc_sk_laddr_hash()`, and refcount helpers `llc_sap_hold/put`.
- Dependencies: generic net core types (`net_device`, `packet_type`, `sk_buff`), hash/jhash helpers, RCU lists, and LLC socket internals referenced indirectly.
- Integration role: `llc_sap` is the hub between frame reception, SAP state machine, and LLC sockets. The hash tables split lookup by bound device and by local address.
- Risks: laddr hashing uses only `laddr->mac`, not `lsap`, so callers must understand the surrounding lookup logic; concurrency is mixed (`spinlock_t`, RCU, refcounting), so lifetime mistakes are plausible around SAP lookup/removal.
- Study notes: this header is mostly interface and object-shape definition. To understand behavior, connect it with `llc_conn.h`, `llc_s_*`, and the receive/send entry points declared here.

## `sources/bpf-next/include/net/llc_c_ac.h`
- Purpose: declares LLC connection-state-machine action IDs and action/timer callback prototypes for LLC type 2 connection handling.
- Important symbols: the large `LLC_CONN_AC_*` numeric action namespace, `llc_conn_action_t`, action functions for sending PDUs, updating flags/state variables, and timer callbacks like `llc_conn_ack_tmr_cb`.
- Dependencies: only forward declarations plus `linux/types.h`; actual semantics depend on `struct sock`, `struct sk_buff`, and timer users elsewhere.
- Integration role: action tables in `llc_c_st.h` reference these callbacks to execute protocol behavior during state transitions.
- Risks: the action ID table is sparse and manually maintained; numeric drift against transition tables would be hard to detect from the type system. There is also legacy naming inconsistency (`rst`, `disc`, `upd`, `send_ack`) that makes table reading slower.
- Study notes: treat this as the “verb catalog” for the LLC connection FSM. The prototypes reveal the protocol surface: timers, sequence variables (`Vr`, `Vs`), busy/retry flags, and many PDU variants.

## `sources/bpf-next/include/net/llc_c_ev.h`
- Purpose: defines LLC connection FSM event types, event IDs, event-qualifier IDs, per-skb event payload layout, and event/qualifier function prototypes.
- Important symbols: `struct llc_conn_state_ev` stored in `skb->cb`, `llc_conn_ev()` accessor, event IDs such as `LLC_CONN_EV_RX_*`, timer-expiry events, and qualifier functions like `llc_conn_ev_qlfy_retry_cnt_lt_n2`.
- Dependencies: `net/sock.h` for `struct sock`; uses skb control buffer as the transport for state-machine metadata.
- Integration role: transition tables in `llc_c_st.h` match incoming events to qualifiers/actions. `llc_conn_space()` is a small inline receive-buffer admission test likely used by event qualification or data delivery logic.
- Risks: `skb->cb` is overloaded storage with no compile-time ownership enforcement; any competing user of control-buffer bytes would corrupt event interpretation. The event space is extensive and partly marked “NOT_USED”, which raises maintenance risk.
- Study notes: understand this header together with `llc_c_st.h`: events identify what happened, qualifiers gate whether it matters in the current state, and action tables do the work.

## `sources/bpf-next/include/net/llc_c_st.h`
- Purpose: declares LLC connection FSM states and the transition-table structures binding events, qualifiers, actions, and next states.
- Important symbols: state constants like `LLC_CONN_STATE_NORMAL`, `LLC_CONN_STATE_AWAIT_REJ`, `NO_STATE_CHANGE`; `struct llc_conn_state_trans`; `struct llc_conn_state`; external `llc_conn_state_table[]`.
- Dependencies: directly includes connection action and event headers.
- Integration role: this is the schema for the LLC type 2 protocol engine. Runtime processing in `llc_conn_state_process()` from `llc_conn.h` likely indexes this table.
- Risks: state numbering is protocol-significant and manual; comments classify states as connected/disconnected but enforcement is external. `NBR_CONN_STATES` excludes `OUT_OF_SVC`/sentinel style values from obvious interpretation, so array indexing discipline matters.
- Study notes: this header is compact but important: it shows the implementation is classic table-driven FSM rather than open-coded switch logic.

## `sources/bpf-next/include/net/llc_conn.h`
- Purpose: internal LLC connection/socket header defining per-socket state, timers, sequencing fields, retransmit queues, and connection-processing APIs.
- Important symbols: `struct llc_timer`; `struct llc_sock` with embedded `struct sock` first; helpers `llc_sk()`, `llc_set_backlog_type()`, `llc_backlog_type()`; connection APIs like `llc_conn_state_process`, `llc_conn_send_pdu`, `llc_lookup_established`.
- Dependencies: timers, `net/llc_if.h`, `net/sock.h`, Linux LLC userspace ABI types, device tracking, skb queues.
- Integration role: `llc_sock` is the concrete transport state carrying SAP linkage, local/remote LLC addresses, retry/timer state, sliding-window variables (`vS`, `vR`, `k`, `rw`), and unacked-PDU queueing for the LLC type 2 engine.
- Risks: many protocol flags are packed as single bytes with implicit semantics (`p_flag`, `f_flag`, `s_flag`, `data_flag`, `cause_flag`); `skb->cb` last-byte backlog tagging is fragile; timer and device lifetime handling are subtle because the struct holds both `net_device *` and `netdevice_tracker`.
- Study notes: this is the main “connection object” definition. Cross-reference fields against action/event names to reconstruct the protocol state machine.

## `sources/bpf-next/include/net/llc_if.h`
- Purpose: network-layer-facing LLC primitive definitions and a small API for establishing connections and sending/disconnecting.
- Important symbols: primitive families (`LLC_DATAUNIT_PRIM`, `LLC_CONN_PRIM`, etc.), primitive directions (`LLC_IND`, `LLC_CONFIRM`), primitive types (`REQ`, `IND`, `RESP`, `CONFIRM`), reset/disconnect/status reason codes, and functions `llc_establish_connection`, `llc_build_and_send_pkt`, `llc_send_disc`.
- Dependencies: device/link-layer headers, Linux LLC ABI, Ethernet helpers, and `net/llc.h`.
- Integration role: provides the semantic vocabulary passed through LLC state events and confirmations; higher layers can reason about connect/reset/disconnect outcomes using these constants.
- Risks: status/reason namespaces are numeric and reused across different confirm/indication contexts, so misuse is easy without careful call-site discipline.
- Study notes: this is interface vocabulary rather than behavior. It becomes meaningful when read beside `llc_s_ev.h` and `llc_c_ev.h`, which embed primitive metadata into skb-backed events.

## `sources/bpf-next/include/net/llc_pdu.h`
- Purpose: LLC PDU format definitions, bitfield/macros for decoding and constructing UI/XID/TEST/type-2 frames, and inline helpers that manipulate LLC headers in skbs.
- Important symbols: header-length constants; SAP bit masks; PDU-type predicates (`LLC_PDU_TYPE_IS_*`); I/S/U command constants; XID and FRMR field macros; packed structs `llc_pdu_sn`, `llc_pdu_un`, `llc_xid_info`, `llc_frmr_info`; inline builders like `llc_pdu_header_init`, `llc_pdu_init_as_ui_cmd`, `llc_pdu_init_as_xid_cmd/rsp`.
- Dependencies: Ethernet headers and skb header access helpers.
- Integration role: this is the low-level wire-format contract for the LLC stack. Higher LLC SAP/connection actions call these builders and decoders to create or parse actual frames.
- Risks: bitfield macros are old-style and easy to misuse; some boolean macros return inverted-looking `0/1` values rather than pure truthy expressions; `PDU_GET_NEXT_Vr(sn)` uses `& ~LLC_2_SEQ_NBR_MODULO`, which is unusual enough to merit verification when studying sequence arithmetic.
- Study notes: separate the content into three layers: header accessors, type 1 helpers (UI/TEST/XID), and type 2 helpers (I/S/U control and FRMR encoding). This file carries much of the protocol’s ABI-level detail.

## `sources/bpf-next/include/net/llc_s_ac.h`
- Purpose: declares SAP-state-machine action IDs and prototypes for connectionless LLC SAP actions.
- Important symbols: `SAP_ACT_*` constants, `llc_sap_action_t`, and action prototypes for unitdata, XID, TEST, and status reporting.
- Dependencies: only forward declarations for `llc_sap` and `sk_buff`.
- Integration role: action arrays in `llc_s_st.h` reference these functions to implement SAP-level state transitions distinct from connection-level LLC type 2 handling.
- Risks: same manual numeric-ID maintenance issue as the connection action header; the action namespace is smaller but still table-coupled.
- Study notes: this is the SAP-level analogue of `llc_c_ac.h`, covering mostly UI/XID/TEST behaviors rather than sliding-window connection control.

## `sources/bpf-next/include/net/llc_s_ev.h`
- Purpose: defines SAP FSM event IDs, the skb-carried SAP event payload, and event predicate prototypes.
- Important symbols: `struct llc_sap_state_ev`, `llc_sap_ev()` accessor, event IDs for activation, UI/XID/TEST RX and request paths, and `llc_sap_ev_t`.
- Dependencies: `linux/skbuff.h` and `net/llc.h`.
- Integration role: feeds the SAP state machine declared in `llc_s_st.h`; `skb->cb` again acts as the event transport object.
- Risks: same `skb->cb` ownership fragility as in the connection event path; SAP and connection layers both use control-buffer overlays, so call-path separation must be strict.
- Study notes: compared with the connection FSM, this is much smaller and focused on service access point lifecycle plus type-1 management traffic.

## `sources/bpf-next/include/net/llc_s_st.h`
- Purpose: declares SAP FSM transition and state-table structures plus the external state table.
- Important symbols: `LLC_NR_SAP_STATES`, `struct llc_sap_state_trans`, `struct llc_sap_state`, `llc_sap_state_table`.
- Dependencies: SAP action and event headers.
- Integration role: schema for the simpler SAP-level finite-state machine that governs activation/deactivation and type-1 service operations.
- Risks: as with the connection FSM, behavior depends entirely on external table contents not shown here; the small state count suggests compact logic but also makes any numbering mismatch more dangerous.
- Study notes: this is the minimal table-driven wrapper around the SAP event/action model.

## `sources/bpf-next/include/net/llc_sap.h`
- Purpose: utility/prototype header for SAP-level frame allocation, primitive saving, return-path handling, and TEST/XID packet emission.
- Important symbols: `llc_sap_rtn_pdu`, `llc_save_primitive`, `llc_alloc_frame`, `llc_build_and_send_test_pkt`, `llc_build_and_send_xid_pkt`.
- Dependencies: basic types plus forward declarations for SAP/socket/device/skb objects.
- Integration role: helper surface used by SAP action implementations to allocate and transmit management frames or preserve primitive context.
- Risks: little type information beyond prototypes, so ownership and skb lifetime rules must be learned from implementations elsewhere.
- Study notes: this file is a narrow support interface; it complements `llc_s_ac.h` rather than defining new state concepts.

## `sources/bpf-next/include/net/lwtunnel.h`
- Purpose: core lightweight tunnel encapsulation interface for routing, including state objects, encapsulation ops registration, redirect flags, and build/fill/xmit hooks with `CONFIG_LWTUNNEL` stubs.
- Important symbols: `struct lwtunnel_state`, `struct lwtunnel_encap_ops`, redirect flags `LWTUNNEL_STATE_{OUTPUT,INPUT,XMIT}_REDIRECT`, `LWTUNNEL_XMIT_{DONE,CONTINUE}`, refcount helpers `lwtstate_get/put`, `lwtunnel_set_redirect()`, and registration/build helpers.
- Configuration: behavior bifurcates hard on `CONFIG_LWTUNNEL`; disabled builds get no-op or `-EOPNOTSUPP` stubs, with extack messaging for invalid encap-type requests.
- Dependencies: rtnetlink/netdevice/skbuff routing core, netlink attrs, RCU, modules, and dst entry hooks.
- Integration role: tunnel providers implement `lwtunnel_encap_ops`; route/nexthop code can attach `lwtunnel_state` to dst entries and optionally redirect output/input/xmit through wrapper functions.
- Risks: redirect setup overwrites `dst->output`/`dst->input` after saving originals, so ordering/lifetime must be exact; headroom logic only applies for redirect cases and only when `headroom < mtu`, which is easy to misread; disabled-config stubs can hide missing feature wiring until runtime.
- Study notes: read this as an interface contract between routing core and encapsulation modules. The split between `build_state`, `fill_encap`, `cmp_encap`, and redirect/xmit hooks shows the intended lifecycle: parse netlink config, allocate state, attach to route, and intercept packet path if flagged.
