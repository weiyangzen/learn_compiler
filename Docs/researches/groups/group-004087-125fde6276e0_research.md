## `sources/bpf-next/net/llc/llc_c_st.c`
- Purpose: declarative LLC2 connection-state machine table. It encodes per-state transitions as `{ event matcher, next_state, qualifier list, action list }` for ADM, SETUP, NORMAL, BUSY, REJ, AWAIT, AWAIT_BUSY, AWAIT_REJ, D_CONN, RESET, ERROR, and TEMP.
- Important symbols: `llc_common_state_trans_*` capture transitions reused across multiple states; per-state arrays like `llc_normal_state_transitions[]` are ordered buckets consumed by `llc_build_offset_table()`/`llc_find_offset()` in `llc_conn.c`; `llc_conn_state_table[]` is the exported state index.
- Dependencies: hard-coupled to `llc_c_ev.h` event predicates, `llc_c_ac.h` action helpers, and `llc_c_st.h` state/transition structs and enum values. The transition arrays rely on zeroed sentinel `llc_common_state_trans_end`.
- Integration role: this file is data for the executor in `llc_conn.c`; no control flow here directly mutates sockets, timers, or PDUs except through action callbacks.
- Risks/study notes: ordering is ABI-like internal contract. If a transition is inserted in the wrong bucket, `llc_find_offset()` will search the wrong slice and silently mis-handle events. Many transitions differ only by qualifiers such as `p_flag`, `retry_cnt`, or `cause_flag`, so understanding protocol behavior requires reading the action helpers. Naming around `llc_await_rejct_*` is typo-prone but internally consistent.

## `sources/bpf-next/net/llc/llc_conn.c`
- Purpose: runtime engine for LLC2 connections: dispatch events through the state machine, manage transmit/unacked queues, do socket lookup/creation, own timer defaults, and bridge LLC states to Linux `struct sock` states.
- Important symbols: `llc_conn_state_process()` is the top-level event executor; `llc_conn_service()` finds a transition and applies actions; `llc_exec_conn_trans_actions()` runs action arrays; `llc_build_offset_table()` precomputes event-bucket offsets; `llc_conn_send_pdus()` clones I-frames into `pdu_unack_q`; lookup helpers search SAP hash tables for established or listening sockets.
- Dependencies: consumes `llc_conn_state_table[]` from `llc_c_st.c`, event/action helpers from `llc_c_ev.h`/`llc_c_ac.h`, PDU mutators from `llc_pdu.h`, SAP hash tables from `llc_sap.h`, and Linux socket/backlog/RCU APIs.
- Integration role: central glue between packet ingress (`llc_input.c`/`llc_conn_handler()`), user-facing interfaces (`llc_if.c`), proc/sysctl observability, and action callbacks that emit PDUs or notifications.
- Risks/study notes: the event skb lifetime/ownership rules are strict; most entry points “consume” the skb. The offset-table scheme is compact but brittle because bucket ordering must stay aligned with `llc_c_st.c`. `llc_conn_send_pdus()` stores the original I-frame in `pdu_unack_q` and transmits a clone, so queue integrity matters for retransmission logic. `llc_sk_reset()` and `llc_sk_free()` intentionally purge queues and timers aggressively.

## `sources/bpf-next/net/llc/llc_core.c`
- Purpose: minimal LLC core/module plumbing for SAP registry and packet handler registration.
- Important symbols: global `llc_sap_list`, `llc_sap_open()`, `llc_sap_close()`, `llc_sap_find()`, and module init/exit registering `llc_packet_type` for `ETH_P_802_2`.
- Dependencies: uses RCU/list/spinlock/refcount primitives and the public SAP structure from `net/llc.h`.
- Integration role: creates the global namespace that `llc_input.c`, `llc_sap.c`, `llc_conn.c`, and `/proc` walkers consume.
- Risks/study notes: SAPs are globally tracked, but sysctl/proc setup elsewhere is mostly `init_net` scoped. `llc_sap_close()` warns if sockets remain, then removes the SAP with RCU freeing.

## `sources/bpf-next/net/llc/llc_if.c`
- Purpose: upper-layer API for LLC2 connection-oriented operations: data send, connect, disconnect.
- Important symbols: `llc_build_and_send_pkt()`, `llc_establish_connection()`, `llc_send_disc()`.
- Dependencies: builds synthetic connection events (`LLC_CONN_EV_TYPE_PRIM`) and hands them to `llc_conn_state_process()`; relies on `llc_lookup_established()` to avoid duplicate connects and on `llc_data_accept_state()`/`p_flag` gating.
- Integration role: this is the user-facing entrance into the connection state machine from socket operations or higher protocols.
- Risks/study notes: data sends are rejected while `p_flag` is set or when the state machine says data is not accepted, and the failure is latched in `failed_data_req`. `llc_establish_connection()` does not itself populate connection addresses; that must happen through state-machine actions or surrounding socket setup.

## `sources/bpf-next/net/llc/llc_input.c`
- Purpose: minimal receive demux for all 802.2 traffic. It classifies frames to station, SAP, or connection handlers, while optionally cloning to a SAP-level `rcv_func`.
- Important symbols: handler registration APIs `llc_add_pack()`, `llc_remove_pack()`, `llc_set_station_handler()`; classifier `llc_pdu_type()`; frame normalizer `llc_fixup_skb()`; entry point `llc_rcv()`.
- Dependencies: uses global SAP lookup from `llc_core.c`, PDU decode helpers from `llc_pdu.h`, and registered handler vectors filled by `llc_sap.c`/`llc_conn.c`/`llc_station.c`.
- Integration role: first LLC layer after Ethernet demux. It strips LLC headers, trims payload for length-encoded 802.3 frames, and then hands ownership onward.
- Risks/study notes: the code intentionally drops promiscuous `PACKET_OTHERHOST` traffic. `llc_fixup_skb()` is subtle: it infers LLC header length from control bits, then may trim by 802.3 length field; malformed lengths are dropped early. Registration is lock-light, using memory barriers and `synchronize_net()` rather than explicit locking.

## `sources/bpf-next/net/llc/llc_output.c`
- Purpose: minimal transmit path for connectionless UI frames and MAC header setup.
- Important symbols: `llc_mac_hdr_init()` and `llc_build_and_send_ui_pkt()`.
- Dependencies: uses `dev_hard_header()`, `dev_queue_xmit()`, and LLC PDU builders (`llc_pdu_header_init()`, `llc_pdu_init_as_ui_cmd()`).
- Integration role: shared low-level output helper used by SAP/station/action code to place a valid 802.2 header over supported link-layer types.
- Risks/study notes: only `ARPHRD_ETHER` and `ARPHRD_LOOPBACK` are handled; anything else returns `-EINVAL`. Ownership is one-way: on MAC header failure the skb is freed here.

## `sources/bpf-next/net/llc/llc_pdu.c`
- Purpose: raw bitfield-level LLC PDU construction and decode helpers for I/S/U frames and FRMR payloads.
- Important symbols: builders like `llc_pdu_init_as_i_cmd()`, `llc_pdu_init_as_rr/rnr/rej_*()`, `llc_pdu_init_as_sabme_cmd()`, `llc_pdu_init_as_dm/ua/frmr_rsp()`, plus `llc_pdu_set_cmd_rsp()`, `llc_pdu_set_pf_bit()`, and `llc_pdu_decode_pf_bit()`.
- Dependencies: depends on layout macros/structs from `net/llc_pdu.h` and `struct sk_buff` data already pointing at LLC headers.
- Integration role: all SAP/connection/station action code uses these helpers to serialize protocol state into wire-format control fields.
- Risks/study notes: this file is protocol-bit critical. `llc_pdu_set_cmd_rsp()` only ORs the SSAP bit, so it reliably promotes to response but does not clear a preexisting response bit back to command. `llc_pdu_set_pf_bit()` for U frames uses `|=` with the prior value, which appears unable to clear an already-set PF bit; that is worth verifying against callers. FRMR construction appends `sizeof(struct llc_frmr_info)` via `skb_put()` and assumes the skb has enough tailroom.

## `sources/bpf-next/net/llc/llc_proc.c`
- Purpose: `/proc/net/llc/{socket,core}` introspection for sockets and LLC2 internal state.
- Important symbols: seq ops `llc_seq_socket_ops` and `llc_seq_core_ops`; `llc_conn_state_names[]`; init/exit via `llc_proc_init()`/`llc_proc_exit()`.
- Dependencies: walks global `llc_sap_list` under RCU plus per-SAP `sk_lock`, and reads connection internals from `struct llc_sock`.
- Integration role: observability/debug surface for live socket inventory, queue sizes, timers, and connection flags.
- Risks/study notes: iteration is delicate because the seq walker may hold `sap->sk_lock` across callbacks and only releases it in `stop()` or when moving SAPs. Output is `init_net`-scoped and based on the global SAP list, not per-net proc trees.

## `sources/bpf-next/net/llc/llc_s_ac.c`
- Purpose: SAP state-machine action implementations for UI/XID/TEST handling.
- Important symbols: receive-side indication actions (`llc_sap_action_unitdata_ind()`, `llc_sap_action_xid_ind()`, `llc_sap_action_test_ind()`), transmit actions for UI/XID/TEST command/response PDUs, and helper `llc_prepare_and_xmit()`.
- Dependencies: uses `llc_sap_ev()` metadata, LLC header/PDU builders, `llc_alloc_frame()` from `llc_sap.c`, and `llc_mac_hdr_init()` for L2 encapsulation.
- Integration role: execution half of the SAP FSM declared in `llc_s_st.c`.
- Risks/study notes: `llc_prepare_and_xmit()` transmits a clone and leaves the original skb for state-machine cleanup; that avoids double-free but means action callers must not assume the passed skb is the on-wire skb. TEST/XID responses reconstruct addresses from the inbound PDU rather than reusing event metadata.

## `sources/bpf-next/net/llc/llc_s_ev.c`
- Purpose: SAP event predicates. Each function is a boolean-style matcher returning `0` on match and `1` otherwise.
- Important symbols: primitive matchers like `llc_sap_ev_unitdata_req()`, `llc_sap_ev_xid_req()`, `llc_sap_ev_test_req()`, and PDU matchers like `llc_sap_ev_rx_ui()`, `llc_sap_ev_rx_xid_{c,r}()`, `llc_sap_ev_rx_test_{c,r}()`.
- Dependencies: reads `struct llc_sap_state_ev` from skb control data and LLC control fields through `llc_pdu_un_hdr()` plus command/response macros.
- Integration role: matching layer used by `llc_find_sap_trans()` in `llc_sap.c` and by the declarative tables in `llc_s_st.c`.
- Risks/study notes: return convention is inverted relative to common C predicates. Event correctness depends on callers setting `ev->type`, `prim`, and `prim_type` consistently before dispatch.

## `sources/bpf-next/net/llc/llc_s_st.c`
- Purpose: declarative SAP FSM tables for inactive/active SAP behavior.
- Important symbols: `llc_sap_inactive_state_transitions[]`, `llc_sap_active_state_transitions[]`, sentinel `llc_sap_state_trans_end`, and exported `llc_sap_state_table[]`.
- Dependencies: consumes the matcher functions in `llc_s_ev.c` and action callbacks in `llc_s_ac.c`.
- Integration role: compact definition of SAP behavior used by `llc_sap.c`.
- Risks/study notes: much simpler than the LLC2 connection FSM, but still order-sensitive because `llc_find_sap_trans()` linearly scans until the sentinel. Only two states are modeled here, so most upper behavior is carried by actions rather than state complexity.

## `sources/bpf-next/net/llc/llc_sap.c`
- Purpose: SAP runtime engine and datagram delivery path. It allocates LLC skbs, runs the SAP FSM, and routes UI/XID/TEST traffic to matching SOCK_DGRAM sockets or multicast listeners.
- Important symbols: `llc_alloc_frame()`, `llc_save_primitive()`, `llc_sap_rtn_pdu()`, FSM helpers `llc_find_sap_trans()` / `llc_exec_sap_trans_actions()` / `llc_sap_next_state()`, ingress `llc_sap_handler()`, and lookup helpers for dgram/multicast sockets.
- Dependencies: relies on global SAP hash tables, the SAP FSM tables, socket queueing APIs, and low-level PDU decode/build helpers.
- Integration role: endpoint for `LLC_DEST_SAP` traffic from `llc_input.c`; also provides allocation helpers reused by SAP and station actions.
- Risks/study notes: `llc_sap_state_process()` assumes `skb->sk` is valid when delivering indications; the receive path sets ownership explicitly before entering it. Multicast delivery batches held sockets in a fixed stack array and flushes in chunks, which keeps lock hold times bounded but makes the code easy to misread.

## `sources/bpf-next/net/llc/llc_station.c`
- Purpose: minimal station component for NULL-DSAP management traffic.
- Important symbols: event recognizers `llc_stat_ev_rx_null_dsap_xid_c()` / `_test_c()`, reply actions `llc_station_ac_send_xid_r()` / `_test_r()`, and registration hooks `llc_station_init()` / `llc_station_exit()`.
- Dependencies: plugs into `llc_input.c` through `llc_set_station_handler()`, uses `llc_alloc_frame()`, `llc_mac_hdr_init()`, and PDU builders.
- Integration role: handles DSAP 0 control frames that are neither SAP-bound nor connection-bound; everything else is dropped after station inspection.
- Risks/study notes: behavior is intentionally tiny. Only XID and TEST commands addressed to NULL DSAP get replies; no broader station FSM exists in this subset.

## `sources/bpf-next/net/llc/sysctl_net_llc.c`
- Purpose: sysctl exposure for LLC timeout tuning.
- Important symbols: `llc2_timeout_table[]` with `ack`, `busy`, `p`, `rej`; `llc_sysctl_init()`/`llc_sysctl_exit()`.
- Dependencies: exports globals defined in `llc_conn.c` and uses `proc_dointvec_jiffies` for jiffies-based timeout parsing.
- Integration role: runtime tuning surface under `/proc/sys/net/llc/llc2/timeout/*`; also creates an empty `net/llc/station` directory node.
- Risks/study notes: registration is for `init_net`, not per-net namespaces. Partial registration failure calls `llc_sysctl_exit()` to unwind both tables.

## `sources/bpf-next/net/mac80211/Kconfig`
- Purpose: build-time configuration for the `mac80211` wireless stack, rate control selection, optional features, tests, and debug instrumentation.
- Important symbols/configuration: top-level `MAC80211`; rate control symbols `MAC80211_HAS_RC`, `MAC80211_RC_MINSTREL`, `MAC80211_RC_DEFAULT_*`, and string `MAC80211_RC_DEFAULT`; optional features `MAC80211_MESH`, `MAC80211_LEDS`, `MAC80211_DEBUGFS`, `MAC80211_MESSAGE_TRACING`, `MAC80211_KUNIT_TEST`; debug menu options like `MAC80211_VERBOSE_DEBUG`, `MAC80211_*_DEBUG`, and `MAC80211_STA_HASH_MAX_SIZE`.
- Dependencies: `MAC80211` depends on `CFG80211` and selects crypto/CRC support. Many debug options depend on `MAC80211_DEBUG_MENU`; mesh debug options also depend on `MAC80211_MESH`.
- Integration role: pure Kconfig metadata that shapes which mac80211 code paths, tests, tracepoints, and debugging aids are compiled into the kernel.
- Risks/study notes: several help texts explicitly warn that debug options are remotely triggerable and unsuitable for production. The default RC string is config-driven, so code consuming `ieee80211_default_rc_algo` must stay aligned with these symbol names.
