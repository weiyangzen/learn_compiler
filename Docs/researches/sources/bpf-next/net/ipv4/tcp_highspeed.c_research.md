# Research: sources/bpf-next/net/ipv4/tcp_highspeed.c

Source group: `group-004071-d7276d50b9c9`
Grouped report: `Docs/researches/groups/group-004071-d7276d50b9c9_research.md`

## `sources/bpf-next/net/ipv4/tcp_highspeed.c`
- Purpose: RFC 3649 HighSpeed TCP congestion-control module using table-driven AIMD parameters for very large windows.
- Important symbols/config: static `hstcp_aimd_vals[]` maps cwnd thresholds to multiplicative-decrease factors (`md`); `struct hstcp` stores current AIMD table index `ai`.
- Core logic: `hstcp_cong_avoid()` behaves like slow start first, then adjusts `ai` so `snd_cwnd` stays within the proper threshold band and grows roughly by `a(w)/w`; `hstcp_ssthresh()` applies table-selected multiplicative decrease.
- Dependencies/integration: standard `tcp_congestion_ops` with Reno undo helper; registration guarded by `BUILD_BUG_ON(sizeof(struct hstcp) > ICSK_CA_PRIV_SIZE)`.
- Risks: cwnd clamp is reduced in `hstcp_init()` to keep MD arithmetic safe (`0xffffffff/128`); table boundaries and while-loop adjustment mean abrupt parameter shifts as cwnd crosses thresholds.
- Study notes: simpler than many others here: the algorithm is almost entirely encoded in the static AIMD table plus one index.
