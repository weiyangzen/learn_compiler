# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_dcb_nl.c

Source group: `group-002496-60876cb91553`
Grouped report: `Docs/researches/groups/group-002496-60876cb91553_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_dcb_nl.c`
Purpose: Linux `dcbnl` interface implementation for user-space DCB configuration. It exposes ETS/PFC/DCBX capability getters/setters, CEE compatibility hooks, DSCP APP handling, and synchronization of kernel DCB app state with driver QoS state.

- Important symbols: `ice_dcbnl_getets/setets`, `ice_dcbnl_getpfc/setpfc`, `ice_dcbnl_getdcbx/setdcbx`, CEE callbacks for PG/PFC state, DSCP app handlers `ice_dcbnl_setapp`/`ice_dcbnl_delapp`, bulk commit `ice_dcbnl_cee_set_all`, and setup/sync helpers `ice_dcbnl_setup`, `ice_dcbnl_set_all`, `ice_dcbnl_flush_apps`.
- Dependencies: Linux `dcbnl` API/types, PF/QoS state, DCB library apply path (`ice_pf_dcb_cfg`), AQ PFC mode switch helper, and standard netdev lifecycle (`dev_open/close`, `netdev_state_change`).
- Integration role: user-kernel control plane. It maps netlink requests onto `desired_dcbx_cfg`, validates mode restrictions (FW-managed, bond membership, DSCP support), and triggers reconfiguration/reset when needed.
- Risks: many setters mutate `desired_dcbx_cfg` in place; DSCP mode transitions are stateful and include automatic default map creation; some operations return “no HW change” values as success-ish control codes; bonding explicitly blocks configuration; DCBNL reset helper briefly cycles the netdev.
- Study notes: `ice_dcbnl_setapp` is the most policy-heavy path because it can switch the port from VLAN QoS to DSCP QoS; compare it with `ice_dcbnl_delapp` for rollback to VLAN mode.
