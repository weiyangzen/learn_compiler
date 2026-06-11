# Research: sources/bpf-next/net/ipv4/tcp_nv.c

Source group: `group-004073-e347cf43edd1`
Grouped report: `Docs/researches/groups/group-004073-e347cf43edd1_research.md`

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
