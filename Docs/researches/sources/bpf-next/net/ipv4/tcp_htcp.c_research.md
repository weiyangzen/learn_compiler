# Research: sources/bpf-next/net/ipv4/tcp_htcp.c

Source group: `group-004071-d7276d50b9c9`
Grouped report: `Docs/researches/groups/group-004071-d7276d50b9c9_research.md`

## `sources/bpf-next/net/ipv4/tcp_htcp.c`
- Purpose: H-TCP congestion-control module for high-speed/long-distance links, adapting both additive increase (`alpha`) and multiplicative decrease (`beta`) using elapsed time since congestion, RTT, and optional throughput-based mode switching.
- Important symbols/config: module params `use_rtt_scaling`, `use_bandwidth_switch`; `struct htcp` stores alpha/beta, RTT extrema, bandwidth estimates, congestion timestamps, and undo snapshots.
- Core logic: `measure_achieved_throughput()` updates RTT/bandwidth estimates from ACK samples; `htcp_beta_update()` and `htcp_alpha_update()` compute current parameters; `htcp_recalc_ssthresh()` applies beta on congestion; `htcp_cong_avoid()` increases cwnd based on alpha-scaled credits.
- Dependencies/integration: uses TCP CA state transitions in `htcp_state()`, ACK sampling via `.pkts_acked`, Reno undo helper, jiffies-based timing, and per-socket private state.
- Risks: bandwidth-switch heuristic can abruptly reset to conservative beta if achieved bandwidth changes too much; undo path restores multiple historical fields and must stay aligned with state transitions.
- Study notes: a useful contrast with Illinois/CDG: H-TCP adapts from time-since-congestion and throughput estimates rather than explicit delay gradients.
