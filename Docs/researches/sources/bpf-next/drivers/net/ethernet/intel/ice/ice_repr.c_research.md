# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_repr.c

Source group: `group-002504-c0ac7e45c245`
Grouped report: `Docs/researches/groups/group-002504-c0ac7e45c245_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_repr.c`
Purpose: port representor lifecycle and netdev operations for VFs and subfunctions in ICE switchdev/eswitch mode.

Important symbols/configuration:
- Stats paths: `ice_repr_inc_tx_stats`, `ice_repr_inc_rx_stats`, `ice_repr_sp_stats64`, `ice_repr_get_stats64`.
- Netdev lifecycle: `ice_repr_vf_open`/`stop`, `ice_repr_sf_open`/`stop`, `ice_repr_reg_netdev`.
- TC offload plumbing: `ice_repr_setup_tc`, `ice_repr_setup_tc_block_cb`, `ice_repr_setup_tc_cls_flower`, `ice_repr_block_cb_list`.
- Creation/removal: `ice_repr_create`, `ice_repr_create_vf`, `ice_repr_create_sf`, `ice_repr_add_vf`, `ice_repr_add_sf`, `ice_repr_rem_vf`, `ice_repr_rem_sf`, `ice_repr_destroy`.
- Discovery/helpers: `ice_netdev_to_repr`, `ice_is_port_repr_netdev`, `ice_repr_get`, `ice_repr_start_tx_queues`, `ice_repr_stop_tx_queues`.

Dependencies:
- ICE eswitch/devlink/SR-IOV/TC/DCB subsystems: `ice_eswitch_*`, `ice_devlink_*`, `ice_vc_notify_vf_link_state`, `ice_add_cls_flower`, `ice_del_cls_flower`.
- Linux netdev APIs, per-CPU stats, flow block callbacks, ethtool hooks.
- `struct ice_repr` from `ice_repr.h`.

Integration role:
- Bridges ICE internal VF/SF objects to Linux representor netdevices, including devlink port exposure and traffic control flower offload hooks.
- VF representors also adjust VF virtual link state and LLDP handling during add/remove/open/stop.

Risks:
- `repr->ops.ready()` is named as readiness but used as an early-return gate in `ice_repr_get_stats64`; the contract reads like “not ready” and is easy to misread.
- Representor add/remove ordering is sensitive: VF path toggles LLDP pass/drop, eswitch VSI config, devlink port creation, and virtchnl ops.
- TC block callback uses a global list head, so block lifecycle correctness depends on surrounding flow block framework behavior.

Study notes:
- VF and SF flows are intentionally parallel, with VF-specific extras for link-state notification and virtchnl/devlink handling.
- Data-plane xmit is delegated entirely through `ice_eswitch_port_start_xmit`; this file mainly handles control-plane wiring and stats.
