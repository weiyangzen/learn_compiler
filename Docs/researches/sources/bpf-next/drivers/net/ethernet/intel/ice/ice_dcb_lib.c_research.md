# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_dcb_lib.c

Source group: `group-002496-60876cb91553`
Grouped report: `Docs/researches/groups/group-002496-60876cb91553_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_dcb_lib.c`
Purpose: higher-level DCB orchestration for PF/VSI runtime. It validates configs, toggles DCB enablement, reconfigures VSIs and rings, coordinates with firmware and aux/RDMA consumers, rebuilds state after reset, and processes LLDP MIB change events.

- Important symbols: `ice_dcb_get_num_tc` derives contiguous TC count; `ice_vsi_set_dcb_tc_cfg`/`ice_vsi_cfg_dcb_rings` project DCB config onto VSIs and queues; `ice_pf_dcb_cfg` is the main apply path; `ice_pf_dcb_recfg` updates VSI TC maps and notifies aux devices; `ice_init_pf_dcb` chooses FW-LLDP vs SW-LLDP mode; `ice_dcb_process_lldp_set_mib_change` handles async local/remote MIB updates.
- Dependencies: uses QoS structs populated by `ice_dcb.c`, DCBNL helpers from `ice_dcb_nl.h`, scheduler/VSI helpers from the main driver, devlink rate tree teardown, and RDMA aux event types.
- Integration role: the policy layer between raw DCB config and actual device/VSI behavior. It is where config changes become queue maps, resets, notifications, and feature flags (`ICE_FLAG_DCB_ENA`, `ICE_FLAG_FW_LLDP_AGENT`).
- Risks: many state transitions depend on lock ordering (`tc_mutex`, RTNL, VSI disable/enable); non-contiguous TC requests are forcibly collapsed to default behavior; `ice_pf_dcb_cfg` mixes SW config mutation, FW programming, and live VSI disruption; pending LLDP MIB events can require execution acknowledgement after local processing.
- Study notes: start with `ice_pf_dcb_cfg` and `ice_pf_dcb_recfg`, then read `ice_init_pf_dcb` and `ice_dcb_process_lldp_set_mib_change`; together they show initial mode selection, steady-state apply, and async reconfiguration flow.
