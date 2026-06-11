# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_tc_matchall.c

Source group: `group-002591-dbc6573949f4`
Grouped report: `Docs/researches/groups/group-002591-dbc6573949f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_tc_matchall.c`
- Purpose: matchall classifier offload for whole-port actions rather than per-flow matches.
- Important symbols: `lan966x_tc_matchall_add()`, `*_del()`, `*_stats()`, with supported actions delegated to `lan966x_police_port_*`, `lan966x_mirror_port_*`, and `lan966x_goto_port_*`.
- Dependencies: TC matchall offload API, flow action helpers, and per-port stored IDs in `port->tc`.
- Integration role: complements flower offload by handling simple global actions on ingress/egress blocks without building VCAP match keys.
- Risks/study notes: only a single action per filter is accepted; delete/stats dispatch infers object type by comparing the filter cookie against stored per-port IDs, so correctness depends on those IDs staying unique and synchronized; goto has add/del support here, but no stats path.
