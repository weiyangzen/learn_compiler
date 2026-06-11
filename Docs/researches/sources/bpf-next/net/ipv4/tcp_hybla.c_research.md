# Research: sources/bpf-next/net/ipv4/tcp_hybla.c

Source group: `group-004071-d7276d50b9c9`
Grouped report: `Docs/researches/groups/group-004071-d7276d50b9c9_research.md`

## `sources/bpf-next/net/ipv4/tcp_hybla.c`
- Purpose: TCP Hybla module designed to compensate long-RTT paths by scaling growth with `rho = RTT / RTT0`.
- Important symbols/config: module param `rtt0` (reference RTT in ms); `struct hybla` stores scaled `rho`, `rho^2`, a fractional cwnd accumulator `snd_cwnd_cents`, enable flag, and minimum RTT seen.
- Core logic: `hybla_recalc_param()` derives fixed-point rho terms from `srtt_us`; `hybla_cong_avoid()` uses exponential-style growth in slow start (`2^rho - 1`, approximated via `hybla_fraction()`) and `rho^2 / cwnd` in congestion avoidance, accumulating sub-packet increments.
- Dependencies/integration: falls back to Reno if disabled by state, reuses Reno ssthresh/undo, and directly manipulates `snd_cwnd`, `snd_cwnd_cnt`, and clamp.
- Risks: initialization forces `snd_cwnd = 2` then replaces it with `rho`; growth depends on fixed-point approximations and caps `rho`’s integer component in slow start (`min(ca->rho, 16U)`), so extreme RTT ratios are intentionally curtailed.
- Study notes: this file is self-contained and arithmetic-heavy; the key idea is fairness compensation for long RTT rather than queue/delay adaptation.
