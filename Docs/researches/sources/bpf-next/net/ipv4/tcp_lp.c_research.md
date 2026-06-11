# Research: sources/bpf-next/net/ipv4/tcp_lp.c

Source group: `group-004073-e347cf43edd1`
Grouped report: `Docs/researches/groups/group-004073-e347cf43edd1_research.md`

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
