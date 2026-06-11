# Research: sources/bpf-next/drivers/net/ethernet/rocker/rocker_ofdpa.c

Source group: `group-002634-11f2744ff1c7`
Grouped report: `Docs/researches/groups/group-002634-11f2744ff1c7_research.md`

## `sources/bpf-next/drivers/net/ethernet/rocker/rocker_ofdpa.c`
- Purpose: OF-DPA-like “world” implementation layered on top of `rocker_main.c`. It builds hardware flow/group programming, VLAN/FDB/neighbor state, bridge/OVS behavior, and IPv4 route offload.
- Important symbols: software table entries (`struct ofdpa_flow_tbl_entry`, `struct ofdpa_group_tbl_entry`, `struct ofdpa_fdb_tbl_entry`, `struct ofdpa_neigh_tbl_entry`), programming helpers `ofdpa_flow_tbl_*` and `ofdpa_group_*`, port state machine helpers (`ofdpa_port_vlan*`, `ofdpa_port_stp_update()`, `ofdpa_port_fdb()`), and exported ops `rocker_ofdpa_ops`.
- Dependencies: Rocker TLV command ABI, switchdev bridge/FDB events, ARP/neighbour core, IPv4 FIB notifier data, and Linux hash tables/timers. It relies on `rocker_cmd_exec()` for all actual hardware installs/removals.
- Integration role: converts Linux bridge, VLAN, FDB, neighbour, and route state into OF-DPA flow/group entries. It is the single mode currently registered in `rocker_world_ops[]`, so Rocker device functionality depends on this file for policy.
- Risks: many state updates modify software tables before or alongside hardware programming, so failed command submissions can leave software/hardware divergence; `ofdpa_fib4_abort()` deletes routing flows while iterating the same hash under lock, so this is an especially sensitive recovery path; neighbour and FDB refresh/remove paths use async/nowait flags heavily, making ordering races plausible.
- Study notes: track three layers: software caches, generated TLVs, then hardware semantics. The internal VLAN mechanism is key: VID 0 is represented by a per-port/per-bridge internal VLAN, which affects untagged bridging, CPU groups, and router MAC rules.
