## `sources/bpf-next/net/ipv4/tcp_ipv4.c`
Purpose: main IPv4-specific TCP implementation. It binds generic TCP state machinery to AF_INET for connect, RX/TX control packets, ICMP handling, request sockets, TIME_WAIT interaction, `/proc/net/tcp`, BPF iterators, and per-net namespace initialization.

Important symbols/configuration:
- `tcp_hashinfo`, `ipv4_tcp_sk`, `tcp_prot`, `ipv4_specific`, `tcp_request_sock_ops`, `tcp_request_sock_ipv4_ops` are the core registration points.
- Active open path: `tcp_v4_pre_connect()`, `tcp_v4_connect()`, `tcp_v4_init_seq_and_ts_off()`.
- Error/PMTU path: `tcp_v4_err()`, `tcp_v4_mtu_reduced()`, `tcp_ld_RTO_revert()`.
- Control packet generation: `tcp_v4_send_reset()`, `tcp_v4_send_ack()`, `tcp_v4_timewait_ack()`, `tcp_v4_reqsk_send_ack()`, `tcp_v4_send_synack()`.
- RX path: `tcp_v4_rcv()`, `tcp_v4_do_rcv()`, `tcp_add_backlog()`, `tcp_v4_fill_cb()`.
- Optional auth support is heavily compiled by `CONFIG_TCP_MD5SIG` and `CONFIG_TCP_AO`; syncookies, procfs, and BPF iterator code are also feature-gated.

Dependencies/integration:
- Deeply coupled to routing (`ip_route_connect`, `dst`, PMTU), inet hash tables, request/timewait sockets, XFRM, TCP AO/MD5, Fast Open, syncookies, PSP policy hooks, BPF cgroup connect hook, and per-net sysctls.
- Supplies the IPv4 half of `struct proto tcp_prot`, so most higher-layer TCP code reaches IPv4 through this file’s callbacks.

Risks:
- Concurrency is central: lockless lookups, RCU, per-CPU control sockets, BH locking, refcount transfers on TIME_WAIT reuse, and backlog coalescing are easy bug surfaces.
- Reset/ACK generation mixes AO, MD5, MPTCP reset options, transparent proxying, and routing assumptions; regressions here can become interoperability or security issues.
- The RX path has many state-dependent branches (`LISTEN`, `NEW_SYN_RECV`, `TIME_WAIT`, established), so small changes can break rare handshake or ICMP cases.

Study notes:
- Read it as four subsystems: active open, ICMP/error handling, RX state dispatch, and observability/registration.
- The procfs/BPF iterator code is not protocol logic, but it exposes the structure of listen/ehash storage and locking.
- `tcp_v4_rcv()` plus `tcp_v4_do_rcv()` is the best entry point for understanding packet flow.

## `sources/bpf-next/net/ipv4/tcp_lp.c`
Purpose: pluggable TCP-LP congestion control module implementing “low priority” behavior by watching one-way delay and backing off before competing Reno-style flows.

Important symbols/configuration:
- Private state: `struct lp` with smoothed/min/max OWD, remote HZ estimate, inference window, and debug flags.
- Core callbacks: `tcp_lp_init()`, `tcp_lp_cong_avoid()`, `tcp_lp_pkts_acked()`.
- Helpers: `tcp_lp_remote_hz_estimator()`, `tcp_lp_owd_calculator()`, `tcp_lp_rtt_sample()`.
- Registration is via `struct tcp_congestion_ops tcp_lp` with Reno reused for `ssthresh` and undo behavior.

Dependencies/integration:
- Depends on TCP timestamps (`rx_opt.rcv_tsval`, `rcv_tsecr`) to estimate remote clock rate and OWD.
- Integrates through the generic congestion-control plugin API; it only overrides growth/drop policy, not the rest of TCP state handling.

Risks:
- If timestamps are missing or noisy, the algorithm mostly becomes inert because OWD validity flags never set.
- OWD and remote HZ math use integer arithmetic and relative timestamps; behavior is sensitive to clock granularity and reordering/noise.
- `LP_WITHIN_INF` and `LP_WITHIN_THR` encode policy with minimal guarding, so threshold tuning errors can make it overly timid.

Study notes:
- The control loop is simple: sample RTT/timestamps, infer OWD trend, then either allow Reno growth or cut cwnd to half/1.
- The “inference” window is the key TCP-LP concept in this implementation.

## `sources/bpf-next/net/ipv4/tcp_metrics.c`
Purpose: per-destination TCP metrics cache plus generic-netlink control plane. It stores learned RTT/cwnd/reordering/Fast Open data and reuses it to seed future connections.

Important symbols/configuration:
- Cache record: `struct tcp_metrics_block`; Fast Open sidecar: `struct tcp_fastopen_metrics`.
- Lookup/update path: `tcp_get_metrics()`, `tcpm_new()`, `tcp_update_metrics()`, `tcp_init_metrics()`.
- Fast Open cache API: `tcp_fastopen_cache_get()` / `tcp_fastopen_cache_set()`.
- Netlink interface: `tcp_metrics_nl_family`, `tcp_metrics_nl_cmd_get()`, `tcp_metrics_nl_cmd_del()`, dump helpers.
- Hash sizing is boot-configurable via `tcpmhash_entries=`.

Dependencies/integration:
- Consumes `dst` metrics, inetpeer-style address objects, per-net namespaces, RCU, a global spinlock for mutation, and a seqlock for Fast Open fields.
- Called by TCP connection teardown/startup paths to persist or seed transport behavior.

Risks:
- Cache management uses a sentinel reclaim pointer (`TCP_METRICS_RECLAIM_PTR`), which is subtle and easy to misuse.
- Global hash mutation lock can become a scalability hotspot.
- Cached transport state can become stale or misleading; timeout refresh tries to mitigate that, but the correctness model is heuristic.

Study notes:
- Kernel stores RTT/RTTVAR internally in microseconds even though netlink preserves compatibility with legacy millisecond-style fields.
- Focus on `tcp_update_metrics()` and `tcp_init_metrics()` first; the netlink code is mostly inspection/deletion plumbing.

## `sources/bpf-next/net/ipv4/tcp_minisocks.c`
Purpose: lifecycle code for “mini sockets”: request sockets and TIME_WAIT sockets. It handles SYN-RECV validation, child socket creation, TIME_WAIT processing, and final transition from full socket to TIME_WAIT.

Important symbols/configuration:
- TIME_WAIT logic: `tcp_timewait_state_process()`, `tcp_time_wait()`, `tcp_twsk_destructor()`, `tcp_twsk_purge()`.
- Child/request-socket path: `tcp_check_req()`, `tcp_create_openreq_child()`, `tcp_child_process()`.
- Setup helpers: `tcp_openreq_init_rwin()`, `tcp_ecn_openreq_child()`, `tcp_ca_openreq_child()`.
- Optional behavior is gated by TCP AO, TCP MD5, SMC, PSP.

Dependencies/integration:
- Called from IPv4/IPv6 receive paths and handshake code; it is shared TCP machinery, not IPv4-only despite living under `net/ipv4`.
- Depends on request_sock metadata, TCP option parsing, congestion-control assignment, ECN state, TFO, and timewait hash management.

Risks:
- `tcp_check_req()` is extremely protocol-sensitive: ACK validity, PAWS, timestamp echo checks, defer-accept, and overflow handling all interact.
- TIME_WAIT logic mixes RFC behavior with Linux-specific mitigations like OOW ACK rate limiting and RFC1337 handling.
- Child creation clones lots of state from listener/request skb; partial initialization bugs here can surface far from the handshake.

Study notes:
- Best mental split: `tcp_check_req()` handles handshake completion; `tcp_create_openreq_child()` materializes the established socket; `tcp_timewait_state_process()` governs post-close safety.
- Watch how timestamp, ECN, AO/MD5, and cwnd state are transferred into the child.

## `sources/bpf-next/net/ipv4/tcp_nv.c`
Purpose: pluggable TCP-NV congestion control module. It uses RTT/throughput slope to detect queue buildup and adjust cwnd before loss, aimed at homogeneous datacenter-style deployments.

Important symbols/configuration:
- Tunables are module params: `nv_pad`, `nv_reset_period`, `nv_min_cwnd`, `nv_cong_dec_mult`, `nv_loss_dec_factor`, growth-rate controls, and evaluation thresholds.
- Private state: `struct tcpnv`.
- Core callbacks: `tcpnv_init()`, `tcpnv_cong_avoid()`, `tcpnv_state()`, `tcpnv_acked()`, `tcpnv_recalc_ssthresh()`.
- Diagnostics: `tcpnv_get_info()` exports Vegas-style info via inet_diag.

Dependencies/integration:
- Built on the generic congestion-control API, but also consumes BPF sockops via `tcp_call_bpf(..., BPF_SOCK_OPS_BASE_RTT, ...)`.
- Uses ACK samples, RTT tracking, and standard TCP cwnd/ssthresh fields.

Risks:
- Heuristic-heavy and parameter-sensitive; module params materially change behavior.
- Assumes RTT is a usable congestion proxy; noisy RTT from coalescing/LRO/TSO can distort decisions.
- Fairness caveat is real in code: it can suppress Reno/CUBIC-friendly loss signaling and therefore misbehave on mixed networks.

Study notes:
- The heart of the algorithm is in `tcpnv_acked()`: compute rate, maintain min RTT, infer ideal cwnd from slope, then gate growth/decrease.
- `nv_base_rtt` and `nv_lower_bound_rtt` are important because they let BPF inject environment knowledge.

## `sources/bpf-next/net/ipv4/tcp_offload.c`
Purpose: IPv4 TCP GSO/GRO support. It segments large outbound TCPv4 skbs, coalesces inbound flows during GRO, and registers the TCPv4 offload callbacks.

Important symbols/configuration:
- GSO: `tcp4_gso_segment()`, shared `tcp_gso_segment()`, fraglist helpers `__tcp4_gso_segment_list()` / `__tcpv4_gso_segment_list_csum()`.
- GRO: `tcp4_gro_receive()`, `tcp_gro_receive()`, `tcp_gro_complete()`, `tcp4_gro_complete()`, `tcp4_check_fraglist_gro()`.
- Init: `tcpv4_offload_init()` registers `net_hotdata.tcpv4_offload`.

Dependencies/integration:
- Sits between TCP and NIC offload infrastructure: `sk_buff`, GRO/GSO helpers, checksum helpers, netdevice features, inet protocol registration.
- Shared `tcp_gso_segment()` is transport-generic enough to be reused by the v4 wrapper after checksum/pseudo-header prep.

Risks:
- Header/checksum rewriting is delicate, especially for fraglists, timestamp propagation, and destructor/sk memory-account transfer.
- GRO merge rules compare ports, flags, ACK sequence, options, checksum state, and decryption state; mistakes can silently corrupt reassembly assumptions.
- `SKB_GSO_TCP_ACCECN` propagation means ECN/CWR handling must stay aligned with newer TCP option semantics.

Study notes:
- Outbound path: validate headers/checksum state, segment, then rewrite per-segment seq/checksum metadata.
- Inbound path: lookup same-flow skb, decide whether to flush, merge if safe, then mark final gso type/count on completion.
