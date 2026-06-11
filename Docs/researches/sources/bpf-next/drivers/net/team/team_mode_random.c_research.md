# Research: sources/bpf-next/drivers/net/team/team_mode_random.c

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/team/team_mode_random.c`
Purpose: random team mode choosing a random tx-enabled port per skb.

- Important symbols: `rnd_transmit()` uses `get_random_u32_below(team->tx_en_port_count)` then `team_get_first_port_txable_rcu()`.
- Dependencies: team mode API and kernel random API.
- Integration role: registers mode kind `"random"`; uses core helpers to mirror team MAC onto ports.
- Risks: choice is over `tx_en_port_count`, then corrected by walking to the first txable port from that index; fairness depends on helper behavior not shown here.
- Study notes: no per-mode state or receive override.
