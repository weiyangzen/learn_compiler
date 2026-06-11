# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_dcb.c

Source group: `group-002496-60876cb91553`
Grouped report: `Docs/researches/groups/group-002496-60876cb91553_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_dcb.c`
Purpose: firmware-facing DCB/DCBX implementation. It fetches LLDP MIBs, parses IEEE and CEE DCB TLVs into driver QoS structs, builds LLDP MIBs for software-controlled mode, manages LLDP/DCBX agent AQ commands, and syncs port ETS state into the scheduling tree.

- Important symbols: AQ wrappers `ice_aq_get_lldp_mib`, `ice_aq_cfg_lldp_mib_change`, `ice_aq_stop_lldp`, `ice_aq_start_lldp`, `ice_aq_start_stop_dcbx`, `ice_aq_get_cee_dcb_cfg`, `ice_aq_set_pfc_mode`; parsers `ice_parse_ieee_*`, `ice_parse_cee_*`, `ice_lldp_to_dcb_cfg`; builders `ice_add_ieee_*`, `ice_add_dscp_*`, `ice_dcb_cfg_to_lldp`; runtime entry points `ice_get_dcb_cfg`, `ice_set_dcb_cfg`, `ice_init_dcb`, `ice_query_port_ets`.
- Dependencies: admin queue transport (`ice_aq_send_cmd`/AQ descriptor helpers), LLDP/DCB constants from `ice_dcb.h`, schedule tree functions from `ice_sched.h`, and QoS storage in `struct ice_port_info`.
- Integration role: translates between firmware LLDP/DCBX wire/config formats and the driver’s internal `ice_dcbx_cfg`; also updates scheduler topology (`ice_update_port_tc_tree_cfg`) to match firmware-reported TC TEIDs.
- Risks: TLV parsing is buffer-format sensitive and mostly trusts encoded structure sizes within fixed LLDP limits; DSCP vs VLAN PFC mode causes bifurcated TLV generation; remote MIB `ENOENT` is intentionally non-fatal; CEE-to-IEEE mapping includes heuristic protocol selection for iSCSI.
- Study notes: best read in three layers: AQ command wrappers, LLDP parse/build helpers, then policy entry points (`ice_get_dcb_cfg`, `ice_init_dcb`, `ice_set_dcb_cfg`). The parser/builder symmetry is deliberate and useful for audits.
