## `sources/bpf-next/net/ipv4/tcp_output.c`
Purpose: core IPv4 TCP transmit-side engine. It builds SYN/SYNACK/data/ACK/RST/FIN packets, computes option layouts, manages write/retransmit queues, does MSS/MTU logic, pacing/TSQ scheduling, retransmission helpers, and active open setup.

Important symbols/configuration:
- Packet timestamping and sequencing: `tcp_mstamp_refresh()`, `tcp_event_new_data_sent()`, `tcp_rate_skb_sent()`, `tcp_update_skb_after_send()`.
- Option planning/writing: `struct tcp_out_options`, `tcp_syn_options()`, `tcp_synack_options()`, `tcp_established_options()`, `tcp_options_write()`.
- Fast paths and queueing: `__tcp_transmit_skb()`, `tcp_write_xmit()`, `tcp_queue_skb()`, `tcp_fragment()`, `tso_fragment()`, `tcp_trim_head()`.
- Flow control / cwnd / nagle / TSO sizing: `tcp_select_window()`, `__tcp_select_window()`, `tcp_cwnd_validate()`, `tcp_nagle_test()`, `tcp_tso_segs()`, `tcp_tso_should_defer()`.
- PMTU and probing: `tcp_sync_mss()`, `tcp_current_mss()`, `tcp_mtup_init()`, `tcp_mtu_probe()`.
- Connection setup/control packets: `tcp_connect_init()`, `tcp_connect()`, `tcp_make_synack()`, `tcp_send_synack()`, `tcp_send_fin()`, `tcp_send_active_reset()`, `__tcp_send_ack()`.

Dependencies and integration role:
- Heavy dependency on `net/tcp.h` internals and per-socket state (`tcp_sock`, `inet_connection_sock`, skb control block).
- Optional integrations are compile/runtime gated: MPTCP, SMC, TCP AO, TCP MD5, cgroup BPF header-option callbacks, IPv6 checksuming, ECN/AccECN.
- Hands packets to AF-specific transmit via `icsk_af_ops->queue_xmit` (`ip_queue_xmit` / `inet6_csk_xmit`).
- Works closely with timer/recovery paths: loss probes, retransmit queues, TSQ deferral, pacing timer, window probes.

Risks:
- Very stateful accounting: `packets_out`, `retrans_out`, `lost_out`, `sk_wmem_alloc`, `snd_nxt/write_seq`; fragmentation/collapse bugs can silently corrupt recovery behavior.
- TCP option packing is space-constrained and order-sensitive; interactions among SACK, TS, AccECN, MPTCP, AO/MD5, Fast Open, and BPF options are easy regression points.
- Concurrency is subtle around deferred work (`TSQ`, timers, BH context) and cloned/skb ownership transitions.
- MTU probing and queue coalescing mutate queued skb structure aggressively; mistakes affect correctness and wire format.

Study notes:
- Read around `__tcp_transmit_skb()` first; it is the main transmit assembly path.
- Then trace `tcp_write_xmit()` for send policy and `__tcp_retransmit_skb()` / `tcp_xmit_retransmit_queue()` for loss recovery output behavior.
- Cross-reference with `tcp_timer.c` and `tcp_recovery.c` for how timers and RACK drive these helpers.

## `sources/bpf-next/net/ipv4/tcp_plb.c`
Purpose: Protective Load Balancing state machine for TCP, using sustained congestion as a trigger to rehash the flow onto another path.

Important symbols/configuration:
- `tcp_plb_update_state()` increments or clears `plb->consec_cong_rounds` based on `cong_ratio`.
- `tcp_plb_check_rehash()` decides whether to call `sk_rethink_txhash()` on forced or idle-triggered rehash.
- `tcp_plb_update_state_upon_rto()` pauses PLB after RTO and resets congestion-round state.
- Controlled by per-net sysctls: `sysctl_tcp_plb_enabled`, `_cong_thresh`, `_rehash_rounds`, `_idle_rehash_rounds`, `_suspend_rto_sec`.

Dependencies and integration role:
- Depends on `tcp_plb_state` embedded in TCP state and on generic socket txhash re-selection.
- Updates TCP stats via `LINUX_MIB_TCPPLBREHASH`.
- Meant to be called once per RTT and on RTO from the broader TCP congestion/recovery flow.

Risks:
- Behavior is highly policy-driven by sysctls; bad thresholds could cause excess rehash churn or inert behavior.
- Wrap handling for `pause_until` is explicit but delicate.
- Only rehashes the socket hash; correctness depends on downstream ECMP/WCMP using that entropy.

Study notes:
- Track callers of these helpers to see which congestion signal feeds `cong_ratio`.
- Compare PLB pause logic with timeout-triggered `sk_rethink_txhash()` in `tcp_timer.c`.

## `sources/bpf-next/net/ipv4/tcp_recovery.c`
Purpose: loss-detection logic for RACK and NewReno, separate from packet transmission itself.

Important symbols/configuration:
- `tcp_rack_reo_wnd()` computes the reordering tolerance window from min RTT, srtt, and recovery sysctl flags.
- `tcp_rack_skb_timeout()` calculates whether a sent skb has aged past RACK’s loss threshold.
- `tcp_rack_detect_loss()` scans `tsorted_sent_queue`, marking expired skbs lost and optionally producing a reorder timeout.
- `tcp_rack_mark_lost()` schedules `ICSK_TIME_REO_TIMEOUT` if waiting longer may resolve reordering.
- `tcp_rack_reo_timeout()` enters recovery if needed and triggers retransmission.
- `tcp_newreno_mark_lost()` handles classic non-SACK loss marking.

Dependencies and integration role:
- Consumes send timestamps from `tcp_output.c` (`tsorted_sent_queue`, `tcp_skb_timestamp_us()`).
- Depends on TCP CA state, SACK bookkeeping, and timer APIs (`inet_csk_reset_xmit_timer`, `tcp_rearm_rto`).
- Integrates with retransmission engine via `tcp_xmit_retransmit_queue()`.

Risks:
- Queue scanning relies on strict ordering and correct maintenance of `tsorted_sent_queue`.
- RACK aggressiveness changes with reordering observations and sysctl flags; mis-tuning can cause spurious loss or slow recovery.
- `tcp_newreno_mark_lost()` may fragment retransmit skbs, so recovery correctness also depends on skb surgery in `tcp_output.c`.

Study notes:
- Read alongside `tcp_output.c` functions that move skbs into `tsorted_sent_queue`.
- Key state fields to follow are `tp->rack.*`, `sacked_out`, `reordering`, and CA state transitions.

## `sources/bpf-next/net/ipv4/tcp_scalable.c`
Purpose: loadable congestion-control module implementing Scalable TCP.

Important symbols/configuration:
- Constants: `TCP_SCALABLE_AI_CNT=100`, `TCP_SCALABLE_MD_SCALE=3`.
- `tcp_scalable_cong_avoid()` uses Reno-style slow start, then additive increase capped by `min(cwnd, 100)`.
- `tcp_scalable_ssthresh()` applies multiplicative decrease by subtracting `cwnd >> 3` (about 12.5%).
- Registers `struct tcp_congestion_ops tcp_scalable` as `"scalable"`.

Dependencies and integration role:
- Pure congestion-control plugin using generic helpers from `net/tcp.h`.
- Integrated by module init/exit via `tcp_register_congestion_control()`.

Risks:
- Very small implementation surface means behavior is mostly encoded in constants; tuning mistakes directly change fairness/aggressiveness.
- No custom telemetry hooks beyond standard CC ops.

Study notes:
- Compare with Reno helpers it reuses (`tcp_slow_start`, `tcp_cong_avoid_ai`, `tcp_reno_undo_cwnd`).
- Useful as a minimal example of a congestion-control module.

## `sources/bpf-next/net/ipv4/tcp_sigpool.c`
Purpose: shared per-CPU pool for TCP-related async hash contexts plus per-CPU scratch buffers, reducing repeated crypto allocation overhead.

Important symbols/configuration:
- Pool metadata: `struct sigpool_entry`, global `cpool[]`, `cpool_populated`, `cpool_mutex`.
- Scratch management: `sigpool_reserve_scratch()`, `sigpool_scratch_free()`, per-CPU `sigpool_scratch.pad` guarded by `local_lock_t`.
- Pool lifecycle: `tcp_sigpool_alloc_ahash()`, `tcp_sigpool_get()`, `tcp_sigpool_release()`, async cleanup work.
- Per-use session API: `tcp_sigpool_start()`, `tcp_sigpool_end()`, `tcp_sigpool_algo()`.
- Payload hashing helper: `tcp_sigpool_hash_skb_data()` walks linear data, page frags, and frag-list skbs.

Dependencies and integration role:
- Depends on Linux crypto ahash API, RCU/BH locking, per-CPU storage, and workqueues.
- Intended for TCP auth/signature features that repeatedly hash skb payloads.
- `needs_key` is stored from crypto flags, implying callers may need algorithm-specific key setup elsewhere.

Risks:
- Lifetime model is subtle: pool entry refcount, cloned `crypto_ahash`, RCU-protected scratch replacement, and local BH lock must all line up.
- `tcp_sigpool_hash_skb_data()` returns `1` on crypto update failure rather than a negative errno, which callers must interpret consistently.
- Pool capacity is bounded by `PAGE_SIZE / sizeof(struct sigpool_entry)`.

Study notes:
- Focus on the two layers separately: long-lived shared pool entries vs short-lived per-call cloned requests.
- The `__cond_acquires(0, RCU_BH)` / `__releases(RCU_BH)` annotations on start/end matter for safe use.

## `sources/bpf-next/net/ipv4/tcp_timer.c`
Purpose: transmit-side timer framework for TCP: retransmit, delayed ACK, zero-window probe, keepalive, compressed-ACK hrtimer, and user-timeout clamping.

Important symbols/configuration:
- User-timeout clamping: `tcp_clamp_rto_to_user_timeout()`, `tcp_clamp_probe0_to_user_timeout()`.
- Timeout policy helpers: `tcp_write_timeout()`, `retransmits_timed_out()`, `tcp_out_of_resources()`, `tcp_orphan_retries()`, `tcp_mtu_probing()`.
- Delayed ACK path: `tcp_delack_timer_handler()`, `tcp_delack_timer()`, `tcp_send_delayed_ack()`.
- Retransmit path: `tcp_retransmit_timer()`, `tcp_write_timer_handler()`, `tcp_write_timer()`.
- Probe/keepalive paths: `tcp_probe_timer()`, `tcp_send_probe0()`, `tcp_keepalive_timer()`, `tcp_set_keepalive()`.
- Other timers: `tcp_fastopen_synack_timer()`, `tcp_compressed_ack_kick()`, `tcp_init_xmit_timers()`.

Dependencies and integration role:
- Drives transmit/recovery actions implemented in `tcp_output.c` and `tcp_recovery.c`.
- Uses `icsk_pending` event multiplexer with timer ids like `ICSK_TIME_RETRANS`, `ICSK_TIME_PROBE0`, `ICSK_TIME_LOSS_PROBE`, `ICSK_TIME_REO_TIMEOUT`.
- Consults many netns sysctls: retries, orphan policy, MTU probing, thin-stream linear timeouts, keepalive, user timeout.

Risks:
- Timer behavior mixes jiffies, usec timestamps, and user-configured millisecond timeouts; unit conversions are easy bug sources.
- Socket ownership deferral via `TCP_*_DEFERRED` flags must stay aligned with `tcp_release_cb()` in `tcp_output.c`.
- Orphan/resource-kill logic intentionally violates ideal TCP liveness for DoS resistance; policy regressions are user-visible.

Study notes:
- Start from `tcp_write_timer_handler()` to understand event dispatch.
- Cross-reference retransmit actions with `tcp_retransmit_skb()` / `tcp_send_loss_probe()` / `tcp_rack_reo_timeout()`.

## `sources/bpf-next/net/ipv4/tcp_ulp.c`
Purpose: registry and attachment logic for pluggable TCP upper-layer protocols (ULPs).

Important symbols/configuration:
- Global registry: `tcp_ulp_list`, protected by `tcp_ulp_list_lock` and RCU traversal.
- Discovery/autoload: `tcp_ulp_find()`, `__tcp_ulp_find_autoload()`.
- Registry API: `tcp_register_ulp()`, `tcp_unregister_ulp()`, `tcp_get_available_ulp()`.
- Per-socket attachment/cleanup: `tcp_set_ulp()`, `__tcp_set_ulp()`, `tcp_update_ulp()`, `tcp_cleanup_ulp()`.

Dependencies and integration role:
- Relies on `struct tcp_ulp_ops` callbacks, module refcounting, and optional module autoload (`request_module("tcp-ulp-%s")`).
- Stores active ULP in `icsk->icsk_ulp_ops`.
- Clears `SOCK_SUPPORT_ZC` on attachment, indicating ULPs may invalidate generic zero-copy support assumptions.

Risks:
- Attachment is one-shot: `-EEXIST` if a ULP is already attached.
- Listener restrictions depend on `ulp_ops->clone`; non-clonable ULPs cannot attach to `TCP_LISTEN`.
- Correct module lifetime depends on matching `try_module_get()` / `module_put()` across init and cleanup paths.

Study notes:
- This file is registry/plumbing only; the substantive behavior lives in specific ULP implementations elsewhere.
- The `update` and `release` callbacks are the main integration hooks to inspect next.

## `sources/bpf-next/net/ipv4/tcp_vegas.c`
Purpose: loadable implementation of TCP Vegas congestion control using RTT-derived queueing estimates.

Important symbols/configuration:
- Tunables exposed as module params: `alpha`, `beta`, `gamma`.
- Vegas state management: `vegas_enable()`, `vegas_disable()`, `tcp_vegas_init()`, `tcp_vegas_state()`, `tcp_vegas_cwnd_event()`, `tcp_vegas_cwnd_event_tx_start()`.
- RTT sampling: `tcp_vegas_pkts_acked()` maintains `baseRTT`, `minRTT`, `cntRTT`.
- Core control law: `tcp_vegas_cong_avoid()` compares expected vs actual throughput using RTT samples and adjusts `cwnd`.
- Netlink export: `tcp_vegas_get_info()` fills `INET_DIAG_VEGASINFO`.

Dependencies and integration role:
- Uses per-CC private storage via `inet_csk_ca(sk)` and the shared `struct vegas` from `tcp_vegas.h`.
- Reuses generic Reno helpers for fallback and slow start.
- Registers as `"vegas"` via `tcp_congestion_ops`.

Risks:
- Requires enough RTT samples (`cntRTT > 2`) before trusting Vegas calculations; otherwise behavior falls back toward Reno.
- Integer arithmetic and truncation shape cwnd behavior, especially when setting `target_cwnd`.
- `baseRTT` is a lifetime minimum; path changes could leave it stale until reinit events.

Study notes:
- The once-per-RTT gating around `beg_snd_nxt` is the key design pattern.
- Compare with `tcp_veno.c` and `tcp_yeah.c`, which reuse similar RTT-sampling ideas differently.

## `sources/bpf-next/net/ipv4/tcp_vegas.h`
Purpose: shared Vegas congestion-control interface and state struct.

Important symbols/configuration:
- `struct vegas` fields: RTT window markers (`beg_snd_nxt`, `beg_snd_una`, `beg_snd_cwnd`), enable flag, RTT sample count, `minRTT`, `baseRTT`.
- Exported helper prototypes for init/state/ACK processing/events/info.

Dependencies and integration role:
- Included by `tcp_vegas.c` and `tcp_yeah.c`.
- Designed to fit inside `ICSK_CA_PRIV_SIZE` as verified by module implementations.

Risks:
- `beg_snd_una` and `beg_snd_cwnd` are not used by plain Vegas here but are part of the shared layout, so consumers must understand field ownership.
- Any layout change is ABI-relevant for in-kernel congestion-control users sharing this private state convention.

Study notes:
- Small file, but important because YeAH embeds `struct vegas` as its first member to reuse helpers and layout expectations.

## `sources/bpf-next/net/ipv4/tcp_veno.c`
Purpose: loadable TCP Veno congestion control, combining Reno behavior with RTT-based congestion-state detection aimed at wireless links.

Important symbols/configuration:
- Fixed-point tuning: `V_PARAM_SHIFT`, `beta`.
- Private state `struct veno`: enable flag, RTT counters, base/min RTT, alternating increment state `inc`, computed `diff`.
- Lifecycle hooks: `tcp_veno_init()`, `tcp_veno_state()`, `tcp_veno_cwnd_event()`, `tcp_veno_cwnd_event_tx_start()`.
- RTT sampling: `tcp_veno_pkts_acked()`.
- Control law: `tcp_veno_cong_avoid()` distinguishes “non-congestive” vs “congestive” state from `diff`.
- Loss response: `tcp_veno_ssthresh()` cuts cwnd by 1/5 or 1/2 depending on state.

Dependencies and integration role:
- Uses generic Reno helpers plus private RTT state in `inet_csk_ca(sk)`.
- Registers as `"veno"` via standard congestion-control hooks.

Risks:
- `veno->cntrtt` is not reset in the shown code path, only `minrtt`; that is deliberate or subtle, but worth checking against expected algorithm behavior.
- Fixed-point thresholding makes behavior sensitive to arithmetic detail and RTT noise.
- Like Vegas, depends on adequate RTT sampling quality.

Study notes:
- Best compared directly with Vegas: both estimate queueing from RTT, but Veno keeps Reno-like mechanics and uses RTT mainly to choose increase/decrease mode.
- Inspect `diff < beta` branch to understand its “wireless-loss-friendly” posture.

## `sources/bpf-next/net/ipv4/tcp_westwood.c`
Purpose: loadable TCP Westwood+ congestion control using end-to-end bandwidth estimation to reset `cwnd`/`ssthresh` after congestion.

Important symbols/configuration:
- Private state `struct westwood`: filtered bandwidth estimates, RTT window timing, byte accounting, RTT min/sample state.
- Initialization and sampling: `tcp_westwood_init()`, `tcp_westwood_pkts_acked()`, `westwood_update_window()`, `update_rtt_min()`.
- Bandwidth estimation: `westwood_do_filter()`, `westwood_filter()`, `westwood_fast_bw()`, `westwood_acked_count()`.
- Recovery behavior: `tcp_westwood_bw_rttmin()`, `tcp_westwood_event()` sets `ssthresh`/`cwnd` on `CA_EVENT_COMPLETE_CWR` and `CA_EVENT_LOSS`.
- Netlink info export via Vegas-compatible info struct in `tcp_westwood_info()`.

Dependencies and integration role:
- Uses ACK event hooks (`.in_ack_event`) in addition to `pkts_acked`.
- Reuses Reno for congestion avoidance and ssthresh baseline behavior outside Westwood’s specific estimation logic.
- Registers as `"westwood"`.

Risks:
- Estimator quality depends on ACK timing and accurate byte accounting across dupacks/partial ACKs.
- Uses jiffies-based RTT tracking, so low-RTT/high-rate paths may see coarser estimation.
- `rtt_min` reset behavior on loss is explicit and can materially change post-loss window targets.

Study notes:
- The distinction between `bw_ns_est` and `bw_est` is the two-stage low-pass filter.
- Read `westwood_acked_count()` carefully; it is the delayed-ACK compensation logic.

## `sources/bpf-next/net/ipv4/tcp_yeah.c`
Purpose: loadable YeAH TCP congestion control, blending Scalable-TCP-style aggressiveness with Vegas-like RTT queue estimation and Reno fallback under competition.

Important symbols/configuration:
- Constants define queue thresholds and reduction behavior: `TCP_YEAH_ALPHA`, `GAMMA`, `DELTA`, `EPSILON`, `PHY`, `RHO`, `ZETA`.
- Private state `struct yeah` embeds `struct vegas` first, then tracks `lastQ`, `doing_reno_now`, `reno_count`, `fast_count`.
- `tcp_yeah_init()` initializes Vegas sampling and clamps `snd_cwnd_clamp`.
- `tcp_yeah_cong_avoid()` uses Scalable AI when uncongested, Reno AI when in Reno mode, and per-RTT Vegas-style queue estimation to switch modes / reduce cwnd.
- `tcp_yeah_ssthresh()` computes loss-time reduction differently depending on how long Reno mode has been active.

Dependencies and integration role:
- Reuses Vegas helpers directly: `.set_state = tcp_vegas_state`, `.cwnd_event = tcp_vegas_cwnd_event`, `.pkts_acked = tcp_vegas_pkts_acked`, `.get_info = tcp_vegas_get_info`.
- Registers as `"yeah"`.

Risks:
- Mixed algorithm design means correctness depends on both Vegas RTT sampling and Scalable/Reno cwnd logic interacting sanely.
- `struct vegas` must remain first in `struct yeah` because shared helper casting assumes that layout.
- Many magic constants drive qualitative behavior; changes can easily alter fairness and stability.

Study notes:
- This is the clearest example in the set of composition by embedding another CC’s private state.
- Compare its queue estimate (`lastQ`) with Vegas/Veno’s `diff` metrics.

## `sources/bpf-next/net/ipv4/tunnel4.c`
Purpose: IPv4 XFRM tunnel protocol multiplexer for IPv4-in-IPv4, IPv6-in-IPv4, and MPLS-in-IPv4 tunnel handlers.

Important symbols/configuration:
- Handler lists: `tunnel4_handlers`, `tunnel64_handlers`, `tunnelmpls4_handlers`; selected by `fam_handlers()`.
- Registration API: `xfrm4_tunnel_register()`, `xfrm4_tunnel_deregister()`, ordered by handler `priority`.
- Receive paths: `tunnel4_rcv()`, `tunnel64_rcv()`, `tunnelmpls4_rcv()` iterate handlers until one consumes the skb, otherwise send ICMP port-unreachable.
- Error paths: `tunnel4_err()`, `tunnel64_err()`, `tunnelmpls4_err()`.
- Optional XFRM callback bridge: `tunnel4_rcv_cb()` and `tunnel4_input_afinfo` under `CONFIG_INET_XFRM_TUNNEL`.
- Module init/fini register/unregister `net_protocol` handlers with `inet_add_protocol()` / `inet_del_protocol()`.

Dependencies and integration role:
- Depends on XFRM tunnel handler objects (`struct xfrm_tunnel`) and IPv4 protocol dispatch.
- Uses RCU for lockless handler traversal and a mutex for registration mutation.
- Protocol coverage is build-conditional on IPv6/MPLS/XFRM config options.

Risks:
- Registration rejects duplicate priorities per family; ordering is semantic, so conflicts matter.
- Receive handler contract is inversion-prone: a handler returns `0` when it consumed the packet.
- Cleanup relies on `synchronize_net()` after deregistration to flush readers.

Study notes:
- This file is framework code; the actual decapsulation logic lives in registered `xfrm_tunnel` handlers elsewhere.
- The family-specific lists plus priority insertion pattern are the core mechanics to remember.
