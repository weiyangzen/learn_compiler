# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/devlink/port.c

Source group: `group-002494-ec8cf0a4eb8f`
Grouped report: `Docs/researches/groups/group-002494-ec8cf0a4eb8f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/devlink/port.c`
- Purpose: implements devlink port operations for PFs, VFs, and dynamically created SF ports, including port splitting and per-port MAC/state controls.
- Important symbols/configuration: `ice_devlink_port_split()` maps devlink split counts onto firmware port-option indices and persists changes via NVM activation; `ice_devlink_create_pf_port`, `ice_devlink_create_vf_port`, `ice_devlink_create_sf_port`, `ice_devlink_create_sf_dev_port` register different devlink port flavours; dynamic SF lifecycle centers on `ice_alloc_dynamic_port()`, `ice_activate_dynamic_port()`, `ice_dealloc_dynamic_port()`, and `ice_devlink_port_new()`.
- Dependencies: uses AQ port-option commands, eswitch attach/detach helpers, VSI allocation/free, xarrays `pf->dyn_ports` and `pf->sf_nums`, SF Ethernet activation hooks, and devlink port ops ABI.
- Integration role: exposes physical/VF/SF connectivity as devlink ports and is the control plane for switchdev-era dynamic subfunctions. It also translates firmware-wide port split capabilities into the devlink physical-port model.
- Risks: `ice_active_port_option` is a file-static global, not per-device, so concurrent multi-device behavior could be surprising; dynamic-port teardown erases from xarrays before all cleanup completes, so failure handling relies on synchronous internals; port split option selection only queries port 0 and assumes firmware options are device-wide.
- Study notes: there are two distinct SF-related objects: a driver-side `ice_dynamic_port` and an auxiliary-device-side `ice_sf_dev`; the devlink ops differ depending on which is being registered.
