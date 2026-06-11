# Research: sources/bpf-next/drivers/net/team/team_mode_roundrobin.c

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/team/team_mode_roundrobin.c`
Purpose: round-robin team mode that cycles egress packets across tx-enabled ports.

- Important symbols: `struct rr_priv { sent_packets; }`, `rr_transmit()` uses `team_num_to_port_index(team, sent_packets++)`.
- Dependencies: team mode API.
- Integration role: registers mode kind `"roundrobin"`; like broadcast/random, it mirrors team MAC onto ports via shared core helpers.
- Risks: `sent_packets` increments without visible locking/atomicity, so exact fairness is approximate under concurrency.
- Study notes: very small mode; most semantics come from team core’s TX-enabled port indexing helpers.
