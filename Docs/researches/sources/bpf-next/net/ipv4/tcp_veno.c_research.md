# Research: sources/bpf-next/net/ipv4/tcp_veno.c

Source group: `group-004074-734e1f64df85`
Grouped report: `Docs/researches/groups/group-004074-734e1f64df85_research.md`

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
