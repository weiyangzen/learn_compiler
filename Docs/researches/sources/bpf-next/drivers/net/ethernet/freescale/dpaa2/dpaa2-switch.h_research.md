# Research: sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-switch.h

Source group: `group-002451-64da622d4a9e`
Grouped report: `Docs/researches/groups/group-002451-64da622d4a9e_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpaa2-switch.h`
- Purpose: internal declarations for the DPAA2 switch driver, including driver-private structs, feature flags, RX/TX buffer sizing, and cross-file prototypes.
- Important symbols/configuration: VLAN state bits (`ETHSW_VLAN_*`), frame/headroom constants (`DPAA2_SWITCH_*`), ACL limits (`DPAA2_ETHSW_PORT_MAX_ACL_ENTRIES`), per-port state in `struct ethsw_port_priv`, global state in `struct ethsw_core`, and ACL/FDB bookkeeping structs.
- Dependencies: Linux netdev/bridge/switchdev headers, DPAA2 MC headers, `dpaa2-mac.h`, and `dpsw.h`. The header also declares the TC offload entry points implemented elsewhere.
- Integration role: this is the contract between `dpaa2-switch.c` and companion DPAA2 switch files. It defines how ports reference FDB domains and ACL blocks, how the control-interface FQs are represented, and how bridge/TC code discovers shared driver state.
- Risks/study notes: `dpaa2_switch_get_index()` assumes `ethsw->ports[i]` is non-NULL; `dpaa2_switch_supports_cpu_traffic()` hard-fails probe unless the MC object supports per-FDB flooding/broadcast and enough FDBs for per-port standalone mode; `dpaa2_switch_acl_tbl_is_full()` permanently reserves room for default trap rules, so ACL capacity is intentionally smaller than the raw table size.
