# Research: sources/bpf-next/net/ipv4/tcp_bic.c

Source group: `group-004071-d7276d50b9c9`
Grouped report: `Docs/researches/groups/group-004071-d7276d50b9c9_research.md`

## `sources/bpf-next/net/ipv4/tcp_bic.c`
- Purpose: legacy BIC TCP congestion-control module. It behaves like Reno for small windows, then uses BIC’s binary-search/linear growth logic for large `snd_cwnd`.
- Important symbols/config: module params `fast_convergence`, `max_increment`, `low_window`, `beta`, `initial_ssthresh`, `smooth_part`; per-socket state in `struct bictcp` (`cnt`, `last_max_cwnd`, `epoch_start`, delayed-ACK estimate).
- Core logic: `bictcp_update()` derives `cnt` = ACKs per cwnd increment from current cwnd vs `last_max_cwnd`; `bictcp_cong_avoid()` uses `tcp_slow_start()` then `tcp_cong_avoid_ai()`; `bictcp_recalc_ssthresh()` applies beta backoff and fast convergence.
- Dependencies/integration: plugs into `tcp_congestion_ops`; relies on helpers from `net/tcp.h` (`tcp_is_cwnd_limited`, `tcp_snd_cwnd`, `tcp_reno_undo_cwnd`, `ack_sample`, `tcp_register_congestion_control`).
- Risks: arithmetic is parameter-sensitive; delayed-ACK compensation rewrites `cnt` and must never hit zero; behavior depends on jiffy-granularity caching in `bictcp_update()`.
- Study notes: compare directly with `tcp_cubic.c`; this file is the simpler predecessor and shares naming/shape (`struct bictcp`, fast-convergence path, beta scaling).
