# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_lib.c

Source group: `group-002508-7b62f047c7ce`
Grouped report: `Docs/researches/groups/group-002508-7b62f047c7ce_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_vf_lib.c`
- Purpose: core VF lifecycle/state library for SR-IOV in the `ice` driver. It manages VF lookup/refcounting, reset orchestration, VSI rebuild/reconfig, host-persistent VF settings, spoof checking, promisc state, and control-VSI helpers.
- Important symbols: `ice_get_vf_by_id`/`ice_put_vf` wrap RCU + `kref`; `ice_reset_vf` and `ice_reset_all_vfs` are the main reset paths; `ice_vf_rebuild_host_cfg` reapplies MAC/VLAN/rate/spoofchk/trust after reset; `ice_initialize_vf_entry` seeds per-VF defaults; `ice_vsi_apply_spoofchk` toggles VLAN and MAC anti-spoof via VSI context.
- Dependencies: heavy coupling to PF/VSI/filter/mailbox/eSwitch/LAG code via helpers like `ice_vsi_cfg`, `ice_fltr_add_mac`, `ice_mbx_*`, `ice_eswitch_*`, `ice_set_*_bw_limit`, `ice_vc_set_default_allowlist`, and VF-specific ops in `vf->vf_ops`.
- Integration role: this is the central bridge between virtchnl-facing VF management and lower-level hardware/VSI primitives. Other virtualization files appear to rely on it for “is VF usable?”, “reset this VF”, “rebuild its persistent admin config”, and “translate PF policy into VF-visible state”.
- Risks: concurrency is delicate: RCU + refcount lifetime, `pf->vfs.table_lock`, `vf->cfg_lock`, and `pf->lag_mutex` all interact around reset paths. Several helpers intentionally continue after partial failure, which preserves progress but can leave a VF disabled or partially restored. Host config replay is best-effort; failures only log.
- Study notes: track the reset sequence in order: notify -> disable/init bits -> hardware trigger -> queue shutdown -> mailbox/promisc/FDIR cleanup -> VSI rebuild/reconfig -> host config replay -> state re-enable. Also note the split between public API in `ice_vf_lib.h` and virtualization-only helpers in the private header.
