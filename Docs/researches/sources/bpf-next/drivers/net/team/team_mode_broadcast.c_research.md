# Research: sources/bpf-next/drivers/net/team/team_mode_broadcast.c

Source group: `group-002705-efee8c7a819d`
Grouped report: `Docs/researches/groups/group-002705-efee8c7a819d_research.md`

## `sources/bpf-next/drivers/net/team/team_mode_broadcast.c`
Purpose: broadcast team mode that transmits each skb on all tx-able ports.

- Important symbols: `bc_transmit()` clones the skb for every eligible port except the last, then sends the original on the last port.
- Dependencies: team mode API and `team_dev_queue_xmit()`.
- Integration role: registers mode kind `"broadcast"`; also reuses core helpers to force port MAC address to the team MAC on port enter/address changes.
- Risks: cloning failures silently reduce fanout; return value reflects whether any transmit succeeded, not whether all did.
- Study notes: no custom receive logic; RX falls back to team core defaults.
