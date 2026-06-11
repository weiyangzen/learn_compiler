# Research: sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_switchdev.c

Source group: `group-002591-dbc6573949f4`
Grouped report: `Docs/researches/groups/group-002591-dbc6573949f4_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/lan966x/lan966x_switchdev.c`
- Purpose: Linux bridge/switchdev integration for flooding, learning, VLAN/MDB object handling, bridge/LAG membership changes, and notifier registration.
- Important symbols: flood/learning helpers (`lan966x_port_set_*_flood`, `lan966x_port_set_learning`), `lan966x_update_fwd_mask()`, `lan966x_port_stp_state_set()`, bridge join/leave helpers, `lan966x_foreign_bridging_check()`, and the notifier blocks `lan966x_netdevice_nb`, `lan966x_switchdev_nb`, `lan966x_switchdev_blocking_nb`.
- Dependencies/configuration: bridge and switchdev core APIs, register programming of PGID/CPU_FWD/PORT_CFG tables, and many driver-local helpers for VLAN, MDB, LAG, FDB flush, and `lan966x_netdevice_check()`.
- Integration role: translates switchdev events into hardware multicast/unicast/broadcast flood masks, STP forwarding masks, learning enablement, and CPU redirection for snooping. It is the control-plane glue between Linux bridge semantics and LAN966X forwarding state.
- Risks/study notes: multicast snooping changes both per-port flags and shared PGID/CPU-forward settings; foreign-bridging checks explicitly reject mixed bridges and multi-switch lan966x topologies; bridge leave resets VLAN state back to host mode, so VLAN config is tightly coupled to bridge membership.
