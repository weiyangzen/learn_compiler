# Research: sources/bpf-next/net/ipv4/tcp_yeah.c

Source group: `group-004074-734e1f64df85`
Grouped report: `Docs/researches/groups/group-004074-734e1f64df85_research.md`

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
