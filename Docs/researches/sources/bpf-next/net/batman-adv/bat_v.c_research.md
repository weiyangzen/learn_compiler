# Research: sources/bpf-next/net/batman-adv/bat_v.c

Source group: `group-004026-e3c2ab4e1bfe`
Grouped report: `Docs/researches/groups/group-004026-e3c2ab4e1bfe_research.md`

## `sources/bpf-next/net/batman-adv/bat_v.c`
- Purpose: BATMAN_V top-level algorithm glue, combining ELP and OGMv2 submodules and defining BATMAN_V-specific algorithm ops, neighbor/originator/gateway dumps, and GW selection heuristics.
- Important symbols: `batadv_batman_v` algorithm ops; interface callbacks (`batadv_v_iface_activate/enable/disable/update_mac`); hardif/mesh init helpers; gateway selection via throughput-based `batadv_v_gw_*`.
- Dependencies: delegates packet formats and timers to `bat_v_elp.c` and `bat_v_ogm.c`; uses generic algorithm registry, gateway client logic, originator/neighbor tables, and netlink family definitions.
- Integration role: the main BATMAN_V backend registered with `batadv_algo_register()`.
- Risks: throughput-based comparisons require consistent `bat_v` ifinfo state; dump helpers assume per-neighbor throughput availability; gateway eligibility logic depends on `sel_class` thresholds in units of 100 kbps.
- Study notes: treat this as orchestration and algorithm policy, not packet-engine detail. Packet TX/RX is in the ELP/OGM files.
