# Research: sources/bpf-next/net/ipv4/tcp_illinois.c

Source group: `group-004071-d7276d50b9c9`
Grouped report: `Docs/researches/groups/group-004071-d7276d50b9c9_research.md`

## `sources/bpf-next/net/ipv4/tcp_illinois.c`
- Purpose: TCP Illinois congestion-control module combining loss and queuing delay, adapting additive increase (`alpha`) and multiplicative decrease (`beta`) from RTT statistics.
- Important symbols/config: module params `win_thresh` and `theta`; `struct illinois` tracks RTT sums/counts, base/max RTT, RTT-round boundary `end_seq`, current alpha/beta, ACKed packets, and low-delay hysteresis flags.
- Core logic: `tcp_illinois_acked()` records RTT samples per round; `update_params()` recalculates alpha/beta once per RTT using `avg_delay()` and `max_delay()`; `tcp_illinois_cong_avoid()` applies slow start or alpha-scaled increase; `tcp_illinois_ssthresh()` reduces by beta-scaled decrement.
- Dependencies/integration: exposes Vegas-format diagnostics through `.get_info`, reuses Reno undo, uses ACK sampling and `snd_nxt` boundaries to define RTT rounds.
- Risks: delay math is bounded by `RTT_MAX` to avoid overflow; parameter adaptation only occurs when enough RTT samples exist; `ca->acked` is consumed/reset across ACK processing, so changes to callback ordering would matter.
- Study notes: Illinois sits between pure loss and pure delay schemes. Its diagnostic export via `INET_DIAG_VEGASINFO` reflects reuse of an existing netlink structure rather than algorithm identity.
