# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_eswitch.c

Source group: `group-002497-030b403fd6f0`
Grouped report: `Docs/researches/groups/group-002497-030b403fd6f0_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_eswitch.c`
- Purpose: manages ICE eswitch mode transitions and representor lifecycle, and provides the basic datapath hooks used in switchdev mode.
- Important symbols/config:
  - `ice_eswitch_mode_set()` / `ice_eswitch_mode_get()` implement devlink eswitch mode control.
  - `ice_eswitch_attach_*()` / `ice_eswitch_detach_*()` create and destroy VF/SF representors.
  - `ice_eswitch_setup_env()` / `ice_eswitch_release_env()` reconfigure the uplink VSI for switchdev.
  - `ice_eswitch_set_target_vsi()` and `ice_eswitch_get_target()` are the Tx/Rx datapath glue using metadata destination and descriptor VSI fields.
- Dependencies: `ice_repr`, `ice_eswitch_br`, `ice_fltr`, `ice_tc_lib`, devlink, xarray, metadata-dst, VSI helpers, and queue control helpers.
- Integration role:
  - Switches the PF between legacy and switchdev control planes.
  - Turns switchdev on lazily when the first representor attaches, and tears it down when the last one detaches.
  - Delegates bridge/FDB offload logic to `ice_eswitch_br_*`.
- Risks:
  - Mode changes are blocked when VFs exist, and switchdev entry is blocked when ADQ is active; callers must handle `-EOPNOTSUPP`.
  - Error unwinding in `ice_eswitch_setup_env()` restores many filter/VLAN/local-loopback settings manually.
  - Representor identity follows `vsi_num`; `ice_eswitch_update_repr()` can rekey the xarray when the VSI number changes.
  - Some locking assumptions are external: VF attach/detach uses `devl_lock`, while SF paths do not here.
- Study notes: separate control-plane mode switching from runtime activation: setting devlink mode alone does not enable switchdev until representors are attached.
