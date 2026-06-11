# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_vlan.c

Source group: `group-002592-521b2b087bae`
Grouped report: `Docs/researches/groups/group-002592-521b2b087bae_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_vlan.c`
Purpose: VLAN membership/state manager for LAN966x, including hardware VLAN table programming, per-port PVID/native VLAN state, CPU VLAN participation, and ingress/egress port reconfiguration. Important symbols: `lan966x->vlan_mask[]` is the source of truth for VLAN membership; `cpu_vlan_mask` tracks VLANs the CPU/bridge wants logically, separate from active hardware membership; `lan966x_vlan_port_apply()` pushes ingress filter, drop policy, tag rewrite, and default VID registers. Dependencies/integration: calls FDB/MDB update helpers when CPU membership changes, uses bridge-related state (`bridge_mask`, `vlan_aware`, `pvid`, `vid`), and programs ANA/REW register families. Risks/study notes: hardware completion failures only log; host/unaware special VIDs are hard-coded integration points; CPU membership is deliberately deferred until a front port exists, so logical and hardware CPU VLAN state can diverge by design.
