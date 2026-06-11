# Research: sources/bpf-next/net/ipv4/tcp_scalable.c

Source group: `group-004074-734e1f64df85`
Grouped report: `Docs/researches/groups/group-004074-734e1f64df85_research.md`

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
