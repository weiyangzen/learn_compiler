# Research: sources/bpf-next/drivers/net/dsa/rzn1_a5psw.c

Source group: `group-002375-a3080e43505c`
Grouped report: `Docs/researches/groups/group-002375-a3080e43505c_research.md`

## `sources/bpf-next/drivers/net/dsa/rzn1_a5psw.c`
- Purpose: DSA driver for the Renesas RZ/N1 A5PSW integrated switch, implementing register-level setup, bridge/isolation behavior, VLAN/FDB management, phylink/PCS integration, stats, MDIO, and platform probe/remove/shutdown.
- Important symbols/configuration: `a5psw_stats[]` enumerates ethtool counters; many helpers manipulate standalone-vs-bridged behavior (`a5psw_port_set_standalone`, flooding/learning bits, management-forward pattern), lookup-table/FDB control (`a5psw_lk_execute_ctrl`, `a5psw_port_fdb_*`), VLAN resource entries, and MDIO command/status registers; `a5psw_switch_ops` and `a5psw_phylink_mac_ops` expose DSA/phylink integration.
- Dependencies: MMIO via `readl/writel`, clocks, OF/MDIO, DSA/phylink, optional PCS objects from `pcs-rzn1-miic`, and register definitions from `rzn1_a5psw.h`.
- Integration role: platform driver instantiates a `dsa_switch`, optionally an MDIO bus and per-port PCS handles, then programs the switch so the designated CPU port becomes the management/tagged path and user ports start in isolated standalone mode.
- Risks: hardware FDB is VID-unaware in visible code, so deleting one MAC for one VID may effectively remove another; bridge offload supports only a single bridge device; VLAN table space is limited to `A5PSW_VLAN_COUNT`; stats use a shared latched hiword mechanism and assume read order correctness; probe path relies on the CPU port being exactly `A5PSW_CPU_PORT`.
- Study notes: the most important model is that isolation/forwarding is expressed through management-forward patterns plus flooding/learning masks, not through a conventional per-port VLAN matrix alone.
