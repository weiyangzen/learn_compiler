# Research: sources/bpf-next/net/ipv4/tcp_vegas.h

Source group: `group-004074-734e1f64df85`
Grouped report: `Docs/researches/groups/group-004074-734e1f64df85_research.md`

## `sources/bpf-next/net/ipv4/tcp_vegas.h`
Purpose: shared Vegas congestion-control interface and state struct.

Important symbols/configuration:
- `struct vegas` fields: RTT window markers (`beg_snd_nxt`, `beg_snd_una`, `beg_snd_cwnd`), enable flag, RTT sample count, `minRTT`, `baseRTT`.
- Exported helper prototypes for init/state/ACK processing/events/info.

Dependencies and integration role:
- Included by `tcp_vegas.c` and `tcp_yeah.c`.
- Designed to fit inside `ICSK_CA_PRIV_SIZE` as verified by module implementations.

Risks:
- `beg_snd_una` and `beg_snd_cwnd` are not used by plain Vegas here but are part of the shared layout, so consumers must understand field ownership.
- Any layout change is ABI-relevant for in-kernel congestion-control users sharing this private state convention.

Study notes:
- Small file, but important because YeAH embeds `struct vegas` as its first member to reuse helpers and layout expectations.
