# Research: sources/bpf-next/net/ipv4/tcp_vegas.c

Source group: `group-004074-734e1f64df85`
Grouped report: `Docs/researches/groups/group-004074-734e1f64df85_research.md`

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
